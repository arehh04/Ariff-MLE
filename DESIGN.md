# DESIGN

> Every number below comes from a command run in this repo; the command is named next to it. Nothing is estimated.

## 1. Overview
The registry publishes company changes to RabbitMQ (at-least-once, out of order, with bad messages). A consumer turns
each message into a normalised event, stores it in an append-only log, and rebuilds the company's current row (a
projection) with its embedding in the same transaction. A FastAPI service reads that table and asks Postgres (pgvector
HNSW index) for the nearest companies.

```
feed -> RabbitMQ[company-events] -> consumer -> Postgres + pgvector <- service (FastAPI) <- portal
                                       |           company_events    append-only log, source of truth
                                       |           companies         current state + embedding (projection)
                                       +-> rejected_events (unattributable messages, raw, counted)
```

| Requirement | Mechanism |
|---|---|
| Latest info wins | Each field comes from the newest event that has it, ordered by the registry's `updatedAt` (then content hash), never by arrival. A newer null cannot erase a value. Shuffled and replayed feeds give an identical database (tests). |
| No lost companies | Every event is kept in the log (key: registration number + content hash, so redeliveries collapse). Unattributable lines go to `rejected_events` and are acked. The consumer acks only after the transaction commits; infrastructure errors are retried, never acked. `scripts.reconcile` proves feed = database. |
| Fast | The service passes the stored vector as a parameter (no re-embedding per request) to an HNSW cosine index. Measured p95 is 6.4 ms for one client, 40.0 ms for eight, including the per-description cap (section 5). |

## 2. What the feed contains
From `uv run python scripts/profile_feed.py` (2,518 lines) and the reconcile output:

| Problem | Count | Handling |
|---|---|---|
| Truncated JSON | 5 | reject `invalid_json`, raw kept, acked |
| Bare `null` line | 6 | reject `not_an_object` |
| Registration number missing / not a string | 7 / 3 | reject `missing_registration_number` / `invalid_registration_number` |
| Registration number case or spaces (2,049 raw strings -> 2,000 companies) | 49 | `strip().upper()` |
| Second event type `company-struck-off` (no `data`) | 8 | status change, company kept |
| `updatedAt` shapes: ISO offset 2,428, `Z` 28, no zone 14, epoch ms 30, missing 7 | | one parser, stored as UTC; no zone = +08:00; missing = oldest possible time (flagged) |
| `data` missing 13 or a string 4 | 17 | company kept, event carries no fields, warning |
| `source` / `ingestedBy` key | 38 / 37 | unified, audit only |
| `state`: 46 raw spellings -> 16 values; also contradicts descriptions | | canonical casing, stored, never embedded or trusted |
| `natureOfBusiness` absent 43, empty 15 | 58 | never overwrites; falls back to `industry. name`, else no embedding |
| Runaway repeated description (max 3,359 chars) | 7 events | collapsed and capped at 512 chars, warning |
| Companies with more than one distinct payload (real updates) | 126 | latest wins |
| Duplicates: 2,497 events -> 2,434 stored | 63 | collapse on content hash |

Not in `docs/02-feed-findings.md`, or different from it:
- The profile counts 58 absent-or-empty descriptions (docs say 51), and 178 distinct raw descriptions (172 after cleaning).
- The largest group of companies sharing one description is **59** (docs and an old code comment said ~43). I fixed the comment.
- The IQR upper fence of description lengths is 96, but the code caps at 512. No description is between 96 and 512 characters, so both flag the same 5 distinct runaway texts (`uv run python scripts/profile_feed.py` prints it: 5 distinct descriptions are over the fence, and none of them is 512 characters or shorter).
- 68 byte-identical lines = 63 duplicate events + 5 duplicate rejects. This is arithmetic from the numbers above, not a separate check.

## 3. Decisions
| Decision | Choice | Why | Rejected alternative |
|---|---|---|---|
| State model | Append-only `company_events` (key: registration number + content hash) and a `companies` projection | Order independence and replay safety fall out of the model; nothing is ever lost | One row with "update if newer": not order independent once null-merging is added |
| Latest wins | Per field, newest non-null by (`updatedAt` DESC, hash DESC) | Deterministic, ignores arrival order, a newer null cannot erase | Last write wins by arrival |
| Bad data | Store raw in `rejected_events` (identical raws counted in `seen_count`) and ack | The queue has no dead-letter exchange and cannot get one; requeueing a poison message loops forever | Requeue / drop |
| Acks | After the transaction commits (tested against a real broker: at the k-th ack at least k events are committed; a crash before commit leaves every message on the queue) | At-least-once delivery means a crash after commit only causes a harmless duplicate | Ack on receipt |
| Failure policy | Bad data: reject and ack. Database or model down (`EmbedderUnavailable`): not acked, retried with back-off (1 s doubling to 30 s). A wrong-size model output or a code bug: the consumer stops (fail fast, nothing acked) | A retry loop cannot fix a misconfiguration, and stopping loses nothing because nothing was acked | Retry everything, or reject everything |
| Text hygiene | Lone surrogates (valid JSON like `"\ud800"`, not encodable as UTF-8) become U+FFFD; NUL is dropped; only the first 20,000 characters of a field are examined; phrases of 8-256 characters repeated 3+ times collapse to one copy | One such message used to crash the consumer; the unbounded repeat regex took 8 s on 20,000 characters | Reject the whole message; unbounded regex |
| Concurrency | `pg_advisory_xact_lock(hashtextextended(reg, 0))` per company, taken in sorted order | Two consumers cannot project from a snapshot that misses the other's uncommitted event; sorted order prevents deadlock | No lock (fails the concurrency test), table lock (serialises everything) |
| Batching | Up to 100 messages or 0.2 s, one transaction; the batch's new texts are embedded *before* the transaction (a guess from the events alone; anything the guess misses is embedded inside, as before) | Fewer round trips; each distinct text embedded once per batch; the slow model never runs while per-company locks are held (tested) | One transaction per message |
| Embedding reuse | Same text and model keeps the stored vector; identical text elsewhere reuses its vector; otherwise embed | The feed has ~172 distinct texts for 2,000 companies | Embed every message |
| Struck-off | Company kept with `status`; default role `portal` hides it (including as the subject, 404), `analyst` sees it; a newer upsert reactivates | Deregistered is not "lost"; role is a stub header, not auth | Delete the row |
| Query shape | Inner `ORDER BY embedding <=> $vector LIMIT pool` (keeps the HNSW index usable), outer sort by distance, same state, registration number; `hnsw.ef_search = 200` with pgvector's iterative scan (`strict_order`); pool 20x the limit, 400 to 1,000 rows; only rows with the same `embedding_model` as the query company are compared | Filters after the index scan would otherwise defeat it, and an iterative scan keeps reading past the first 200 candidates when a filter (such as hiding struck-off companies) removes them (a test panel came back empty without it); the outer sort makes ties deterministic; cosine distance between two different models means nothing | Filter and tie-break in one query (planner stops using the index) |
| Identical descriptions | At most 2 companies per identical embedded text in one panel (`maxPerDescription`, 1-50, default 2), the best-ranked by the same tie-break | 172 distinct texts for 2,000 companies: without a cap, SYN-000101's top 20 were all the same text at score 1.0 and its English twin only appeared at rank 21 | No cap (a panel of copies), or 1 per text (hides that exact twins exist) |
| Errors | RFC 7807 `application/problem+json`, no stack traces | Contract in `docs/04-api.md`; portal branches on `status` | Ad hoc JSON |
| Embedding model | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (384-d, CPU); hashing only for tests and as a fallback | Section 6: the English-only suggestion is worse than hashing on Malay queries | `BAAI/bge-small-en-v1.5` (the suggested default) |
| Vector length | The embedder L2-normalises every vector (the model returns lengths of 2.6 to 6.0) | Cosine ranking does not need it, but unit vectors make cosine equal the inner product, so a later switch to `<#>` stays correct | Leave raw lengths and only fix the docstring |
| Model name | Stored on every row | A model swap re-embeds touched companies; the similarity query only compares rows of one model, so during a partial swap a company has fewer neighbours until it is re-embedded | Implicit global model |
| SQL | All in `mle/repository.py`, parameterised, no ORM | One place to audit; no string-built SQL | ORM, or Alembic (one idempotent migration file does the job) |
| Image | One image for API and consumer, model baked in at build, non-root | No download at start-up | Two images |

## 4. Assumptions
1. A timestamp without an offset is Malaysia time (+08:00): 2,428 of the 2,500 dated events carry +08:00. Integers are epoch milliseconds.
2. Identity is `strip().upper()` of a string registration number. Integers and empty values are junk and rejected.
3. `data` is a snapshot, but a newer null or empty field never erases an older value (the feed merges several sources).
4. `company-struck-off` means deregistered. The company is kept and its status changes; a later newer upsert reactivates it.
5. `X-Role` (`portal` default, `analyst`) only controls visibility. It is a stub, not authentication; any other value is a 422.
6. `state` is unreliable: stored with canonical casing, never embedded, only used as a tie-break and an optional filter.
7. A company without a description is still stored and fetchable. It gets no embedding when it has neither description nor industry; the API answers 200 with `results: []` and `meta.reason: "no_description"`.
8. The registry owns the queue: it is declared `durable=True` with no other arguments (a mismatch raises `PRECONDITION_FAILED`).
9. Data preparation flags, never drops: descriptions over 512 characters are collapsed and capped with a warning, and years outside 2000-2100 are treated as invalid timestamps with a warning. No company is dropped for being an outlier.
10. A message with no usable `updatedAt` gets the oldest possible time, so any dated event overrides it. This includes `company-struck-off`: a struck-off event without a usable time loses to any dated upsert, so the company stays active (none of the feed's 8 struck-off events lacks a time; `scripts.reconcile` reports 8 of 8 struck off).
11. When two events carry the same record, the stored `source` is the smaller one (`LEAST`), so it does not depend on arrival order.
12. The data is synthetic (`SYN-` numbers). Tests use a separate database, `companies_test` (and their own RabbitMQ queues, never `company-events`).
13. Free text is cleaned but never rejected for its content: lone surrogates become U+FFFD, and only the first 20,000 characters of a field are examined (the feed's longest is 3,359).

## 5. Results (pasted from real runs)
Machine: AMD Ryzen 7 170 (16 threads), 7.6 GB RAM visible to WSL2 (Linux 6.18), Postgres 16 + pgvector 0.8 and RabbitMQ in Docker
Desktop, one uvicorn process, benchmark client on the same machine. Dev database: 2,000 companies, 1,996 with embeddings.

**Reconcile** (`uv run python -m scripts.reconcile`, exit 0):
```
feed: 2518 lines = 2497 events + 21 unattributable
companies: expected 2000, stored 2000
struck off: expected 8, stored 8
without embedding: expected 4, stored 4
events: expected 2434, stored 2434
rejects: 21 lines in 16 distinct rows; stored 16 rows, seen_count sum 63

OK: the database matches an independent fold of the feed.
```
That is the long-lived dev database, which has had several publishes, hence `seen_count sum 63`. A fresh clone of the repo,
following the README once (publish once, consumer drained), gives the same output with `seen_count sum 21` and exit 0.
The "expected" side is a separate plain-Python fold of the feed (not the production SQL), so the two can disagree.

**Tests and checks:** `uv run ruff check .` clean, `ruff format --check` clean (56 files), `CI=1 uv run pytest -q`: **671 passed**
in 183.3 s, none skipped (653 before the per-description cap and vector normalisation). They include seeded randomised event histories checked against the same independent fold, shuffle
and replay proofs, a threaded concurrency test, fuzzing of the parser, API matrices (roles, filters, errors, outage), and
consumer tests against a real RabbitMQ (ack order, crash leaves the queue intact). Unit tests alone (`pytest tests/unit`) pass
with Postgres and RabbitMQ unreachable (356 passed). In CI a missing service fails the run instead of skipping.

**Mutation checks** (break the code on purpose, see red, restore, see green; all run in this session on the final code):
- Count every event as new, or skip merging `source` on a duplicate (`mle/repository.py`): the oracle tests fail (the first mutant stopped at its first failure, the second failed 4 seeds); the write-path tests pass restored.
- Remove the per-company advisory lock (`mle/repository.py`): the concurrency tests fail in 3 of 3 runs (4, 4 and 3 of 4 tests fail); all 4 pass restored.
- Ack before the write (`mle/consumer.py`): both new broker tests fail. Swallow the write error and ack anyway: the crash test fails.
- Drop the `embedding_model` filter from the similarity query: `test_vectors_from_another_model_are_never_compared` fails.
- Make reconcile ignore wrong values: 2 tests fail. Make it ignore undercounted rejects: 1 test fails. All 12 pass restored.
- New tests written before their fix and seen failing first: the company lock held during embedding (`[False]` instead of `[True]`), lone surrogates in six fields (6 failed), the quadratic repeat regex (8 s on
  20,000 characters), an unencodable text in the isolated retry path, and a model failure that must be retried.
- Embedding before the transaction first re-embedded redelivered old events on a replay; the existing `test_replaying_the_feed_changes_nothing` failed (3 cases) and caught it. The fix: only events not already in the log are considered.
- Earlier, the randomised oracle found two real defects, both fixed: `source` depended on arrival order, and an industry filter value
  with surrounding whitespace was not stripped before matching (`test_industry_filter_ignores_case_and_padding`).

**Latency** (`uv run python -m scripts.bench`, API on :8000, 1,000 random `GET /v1/companies/{reg}/similar?limit=10`, after 50 warm-up):

| client threads | p50 ms | p95 ms | p99 ms | max ms | req/s | errors |
|---|---|---|---|---|---|---|
| 1 | 3.8 | 5.7 | 6.8 | 8.9 | 247 | 0 |
| 8 | 31.3 | 38.8 | 42.5 | 52.5 | 254 | 0 |

(Measured on the machine above, before the per-description cap.)

After the per-description cap, measured in a different place: a cloud container with 4 vCPUs, same compose images and
data, same command. Not directly comparable with the rows above (different machine).

| client threads | p50 ms | p95 ms | p99 ms | max ms | req/s | errors |
|---|---|---|---|---|---|---|
| 1 | 5.0 | 6.4 | 7.9 | 11.7 | 195 | 0 |
| 8 | 27.4 | 40.0 | 48.7 | 60.0 | 283 | 0 |

The same container measured p95 5.4 ms (1 client) and 44.9 ms (8 clients) with the old query, so the cap costs about 1 ms
at one client.
The target was p95 < 100 ms; both rows meet it. Throughput does not grow with eight threads (about 250 req/s in both): one
uvicorn process is the limit, so 8 clients just queue (about 8 x the single-client latency).

**EXPLAIN** (same script, `EXPLAIN (ANALYZE, BUFFERS)` of the exact query, vector literal removed):
```
Limit  (actual time=0.709..0.710 rows=10)
  ->  Incremental Sort  Sort Key: distance, (state = 'Melaka') DESC, registration_number
        ->  Limit  (actual time=0.489..0.646 rows=38)
              ->  Index Scan using companies_embedding_hnsw on companies
                    Order By: (embedding <=> '[...]'::vector)
                    Filter: (embedding IS NOT NULL) AND (registration_number <> 'SYN-000404')
                            AND (embedding_model = 'sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2')
Planning Time: 0.104 ms   Execution Time: 0.767 ms
```
That plan is from before the per-description cap. With the cap the pool is 400 rows, and at 2,000 rows the planner now
prefers a sequential scan with a top-N sort (exact; `Execution Time: 5.857 ms` for SYN-000101) over the HNSW index. It is
right at this size; the index matters at larger sizes, and two tests force the index path (`enable_seqscan = off`) and
check the iterative scan there. Of the 3.8 ms client p50 (single client), under 1 ms is this query's execution time (different companies, so only roughly comparable); I did not break the remainder down (HTTP, company lookup, JSON).

**Index accuracy** (`uv run python -m scripts.check_recall`, with the model filter): for all 1,996 companies, the indexed top-10
equals the exact brute-force top-10 (`enable_indexscan = off`, no pool limit), both as a set and in order:
`1996 companies: identical top-10 set 1996, identical order 1996`. Re-run after the cap, comparing the capped query with an
exact capped query: the same line, 1,996 of 1,996.

**Capped panels fill** (a one-off check against exact search for all 1,988 active companies with embeddings): with the cap
and the old pool (100 to 200 rows, no iterative scan), 503 panels at limit 10 and 1,388 at limit 50 came back short. With the
new pool: 0 short and 0 different from exact at both limits. An exact pass over the data showed filling a capped limit-10
panel needs up to 153 nearest rows, limit 50 up to 488; that set the pool size.

**Vector length:** the stored vectors had lengths of 2.63 to 5.97. After the embedder change, the dev database was brought
in line once with `UPDATE companies SET embedding = l2_normalize(embedding) WHERE embedding IS NOT NULL AND
abs(vector_norm(embedding) - 1) > 1e-6` (1,996 rows). Three 20-result panels had identical order before and after; two score values moved in
the sixth decimal (float32 rounding), and `scripts.check_recall` gave the same line.

**Image:** 1.89 GB before, 1.1 GB after removing the uv cache from the layers and the duplicated `chown` layer (`uv` is now pinned to 0.13.9).
The model is 241 MB and the virtualenv 276 MB; I did not shrink those. API container: `healthy`, `/healthz` and `/readyz` 200. The same image
used as the consumer reported `unhealthy` (the health check probes the API's port), so the README runs it with `--no-healthcheck`; verified: no health state, and it consumes.

**Surprises:**
- The index scan returned 38 rows although the pool is 100, yet matched exact search for every company, so the early stop did not change any answer here.
- The English-only model (`bge-small`) scored below the hashing placeholder on Malay queries (section 6).
- Eight threads gave no extra throughput.

## 6. Deep dive (<= 1 hour)
**Recommendation quality: does "similar" find the same business type, in English and in Malay?**

The feed has only 172 distinct descriptions for about 2,000 companies, and every business type appears in English and
Malay (`docs/02-feed-findings.md`, row 16). So an English-only model should under-match Malay. I measured it with
`scripts/eval_quality.py` (`uv run python -m scripts.eval_quality`).

*Method.* 42 business types come from keyword rules (an English and a Malay pattern per type). They use no model and not
the feed's coarse `industry` field; the pattern that matched also gives the language. For each description I rank every
other distinct description by cosine similarity (identical text is never a candidate) and score the top 10. Queries are
weighted by how many companies carry the description. `P@10` is the share of the top 10 with the same type. It cannot
reach 1.0 when a type has fewer than 10 other texts, so `capped` divides by `min(10, same-type texts)` instead. "masked"
replaces city names with `CITY` so a shared word like "Ipoh" gives no free credit.

| model (dim 384) | text | P@10 | capped | English queries | Malay queries |
|---|---|---|---|---|---|
| hashing placeholder | masked | 0.157 | 0.279 | 0.267 | 0.298 |
| `BAAI/bge-small-en-v1.5` | masked | 0.185 | 0.347 | 0.410 | 0.245 |
| `paraphrase-multilingual-MiniLM-L12-v2` | masked | 0.275 | **0.990** | 0.994 | 0.983 |

Unmasked (raw) text, capped / English / Malay: hashing 0.247 / 0.235 / 0.267, bge-small 0.353 / 0.426 / 0.234,
multilingual 0.987 / 0.992 / 0.979. Masking changes no conclusion.

*Reading it.* The English-only model is no better than the hashing baseline on Malay queries (0.245 vs 0.298) and finds
about 0.41 of the English ones. The multilingual model is near the ceiling for both languages. Its weakest queries are
the Malay parcel-delivery texts (capped 0.70), because that type has 17 same-type texts and 7 of the top 10 matched.
Recommendation: keep the multilingual model as the default (it also fits the 384-d `vector(384)` column).

*What this does not show.* 24 of the 42 types have exactly one same-type partner (the other-language twin) and 11
English-only types have none and are excluded, so the capped score is mostly "does the model find the translation".
The corpus is 172 short, template-like texts, so real descriptions will be harder. The labels were written by reading
these same descriptions, and business type is a proxy for "a human finds this similar". The metric also ignores latency,
index size, struck-off companies and companies with no description.

## 7. 10x volume
Reasoning from the measurements above; I did not run a 10x test.
- **Consumer.** Work per message is mostly one batched transaction, and embedding cost scales with *distinct texts* (~172 now), not companies, because of the reuse rule. More consumers are safe because of the per-company advisory lock (the concurrency test fails without it); they only contend on the same company. Batch size and wait are settings.
- **Event log.** 2,434 events for 2,000 companies today (about 1.2 each). Growth is linear in the number of real changes. The projection only reads the events of the companies in the batch. Later: partition or archive old versions.
- **Reads.** One uvicorn process serves about 249 req/s here, and eight clients just queue. Scale with several workers or replicas behind a pooler (not measured). An HNSW index over ~20,000 rows is still a small index.
- **A real limit I can see.** If the same text mix scaled 10x, the largest group of identical descriptions would be about 590 companies, and filling a capped limit-50 panel would need several thousand nearest rows, more than the 1,000-row pool. The iterative scan keeps the panel from coming back short, but the per-group tie-break would then only see part of the group. Fix: index one vector per distinct text (a `descriptions` table), rank texts, then expand each to its best 2 companies.
- **Backfills and model changes.** The model name is stored per row, so a re-embed job can find stale rows. The job is not built (section 8). Because similarity only compares rows of the same model, a model swap is safe but incomplete until every company is re-embedded: a company on the new model sees only the companies already on it.
- **Monitoring.** Queue depth and consumer lag, reject rate and `seen_count`, batch time, API p95 and 5xx rate, count of companies without embeddings.

## 8. What's left
- Observability: metrics, tracing and alerts (only log lines exist now).
- Re-embed job for a model change (the schema supports it; nothing runs it). Until it exists, a swap leaves companies on the old model without neighbours on the new one.
- Optional GPU extra for a larger model: not set up and untested; `scripts/eval_embeddings.py --cuda` is untested.
- Authentication and rate limiting; `X-Role` is a visibility stub.
- Further diversification: identical texts are capped at 2, but the same business in two languages still takes 4 of the top 10 (for example 2 Malay and 2 English pharmacy texts for SYN-000101). Grouping by meaning rather than exact text is not built.
- Load and chaos tests: no 10x run, no broker or database kill during a long run; consumer shutdown during a real database outage is only unit tested.
- The distinct-text index from section 7.
- Test suite speed (about 3 minutes); image size (1.1 GB, mostly the model and the virtualenv).
- No test restarts the broker mid-run, and the consumer is only unit tested through a database outage.
- Quality evidence is on 172 short template-like texts with business-type labels I wrote; no human relevance judgement.

## 9. AI tools used
- **Tools.** Claude Code (model Sonnet 5.5) in this repo, working prompt by prompt from `prompts/00` to `12`, with the `ponytail` and `superpowers` plugins and some skills from the `mattpocock` collection that I had it install (for a question-and-answer session to check my understanding). The `AGENTS.md` rules (honesty, small steps, ask before decisions) applied to it throughout.
- **What the assistant did.** Planning each step, writing the code in `mle/`, `scripts/` and `tests/`, the `Dockerfile` and CI workflow, running profiles, evals, benchmarks and the test suite, debugging, two review passes, a final adversarial review (prompt 12) whose findings it then fixed at my request, and drafting this file and the README from those runs.
- **What I did.** I made the design decisions listed in `AGENTS.md` (embedding model, struck-off meaning, null handling, timezone, deep-dive topic). I set up the prompts, docs and `AGENTS.md` for the assistant (the template files come from the assessment). I did not write the modules in `mle/`, `scripts/` or `tests/` from scratch; I made some small hand edits and fixes that I did not track individually.
- **What I reviewed.** I read the code and can explain every file. My changes mostly went through the assistant as requests rather than hand edits.
- **Data.** The feed is synthetic. The assistant, like any session in Claude Code, saw feed excerpts and outputs while working. The embedding model runs locally on CPU, and no paid embedding or LLM API is used by the product.
- **Review and fix session.** A later Claude Code session (model Opus 5.5) reviewed the code against the template, ran it end to end, and at my request made the per-description cap, the vector normalisation, the one-connection change and these document updates, test-first. I chose the cap of 2 and normalising in the embedder when it offered options.
- **Check on the numbers.** Every measurement above was produced by a command run in the assistant's session; the commands are in the README so they can be re-run.
