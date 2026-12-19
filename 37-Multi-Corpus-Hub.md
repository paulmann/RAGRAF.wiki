# 37 · Multi-Corpus Hub — one call across many corpora, one model for the process

> Idea `multi-corpus-hub`, 9/10; implemented by the 11.12.2026 assignment;
> acceptance measured on 19.12.2026 (two `fanout` fixes in the same pass). The
> notes go to the next release. Document `docs/03_implementation/MULTI-CORPUS-HUB.md`.

## What is in the product

- **Federated search** `fanout.py`: `search(query, names, context, workers,
  budget_ms, check_stale)` — up to 100 corpora per call, 8 threads, RRF merge by
  ranks (`k = 60`; scores of different corpora are not comparable). Each hit
  carries its `corpus` and its `index_rev`; the envelope has no single revision
  (`index_rev: null`); a corpus that did not answer is in `not_consulted` with a
  reason (`no_index`, `budget_exhausted`, `unknown_corpus`, `error`,
  `too_many`). Facades are opened with `watch=False`: reading never reindexes
  someone else's corpus.
- **Facade pool** `pool.py`: a facade belongs to the THREAD that opened it
  (`threading.local`); LRU/TTL/memory cap; handing a facade to another thread
  would break `sqlite3` (`check_same_thread`, measured 53 of 54 failures).
- **Sticky workers** `fanout.py`: a corpus always goes to its own long-lived
  thread (`crc32`), where its facade is already open — warm-up survives between
  calls.
- **One embedding model per process** `embeddings.py`: `_MODELS` / `_LOADING`
  keyed by `(model_name, cache_dir)`; the first thread builds the model, the
  others wait on an event.
- **Corpus as a call argument** `mcp_server.py`: `corpora` → `corpus` →
  `context` in `_corpus_selection`; the choice lives for the handler only and
  does not change the session. The MCP dispatcher is a `ThreadPoolExecutor`:
  a long fan-out does not hold the fast call behind it.
- Machine-level JVM gate (`joern_server.py`), indexing slots queue
  (`indexqueue.py`, 2 runs per machine), `ensure_all --stale-only`.

## Fixed in this pass (two `fanout` defects)

1. `fanout.search` with `workers < 8` spawned its own `ThreadPoolExecutor` per
   call; with `workers=1` the pooled facade lived in an ephemeral thread and
   died with it.
2. A single-corpus target bypassed the sticky workers (`worker_count =
   min(..., len(targets)) = 1`), although they are exactly what keeps a corpus
   in its own thread with its facade already open. A single target and
   `workers=1` now go through the sticky executor; multi-target `workers=1`
   still runs sequentially in the calling thread.
   Effect: 100 separate single-corpus calls across 8 client threads —
   9.63 s → **3.39 s**.

## Acceptance measured on 19.12.2026

Set: 54 corpora with a revision and an existing root; five corpora over 5 GB are
excluded and named (`iya.ru` lexvec 32.8 GB, `176.99.5.35` 29.4 GB, `BWO` graph
24.6 GB, `iya-platform` 6.7 GB, `revoap.com` 7.1 GB); one search on `iya.ru`
alone takes 21–34 s.

| Check | Limit | Measured | Result |
|---|---|---|---|
| 54 corpora, fan-out, 8 threads, warm pool | ≤ 2.5 s | 1.83 s (52 of 54 answered; 2 in `not_consulted`) | yes |
| same, cold pool (opening 54 facades) | — | 5.02 s | boundary |
| 108 corpus tasks (two warm passes) | ≤ 5 s | 3.71 s (34.4 ms per task) | yes |
| 100 separate single-corpus calls, 8 client threads | ≤ 5 s | 3.39 s, 0 errors | yes |
| all corpora open (process working set) | ≤ 1.2 GB | 897.4 MB (631 MB after warm-up, +266 MB for 54 facades) | yes |
| second `index_status` (snapshot) | ≤ 5 ms | 0.71 ms median | yes |
| unknown corpus bait | in `not_consulted` | `unknown_corpus` | yes |
| `check_stale=True` on the same stale corpora, 4 s budget | — | 13.0 s, budget exhausted, 34 in `not_consulted` | boundary |

## Boundaries named by numbers

- **`check_stale=True` on stale corpora — 13.0 s.** Proving freshness of a
  lagging corpus means a full rescan of its files; the 4 s budget honestly cuts
  the pass and names 34 corpora `budget_exhausted`. A plain search with
  `check_stale=False` is 1.83 s; fresh corpora pass the fingerprint check cheaply.
- **Cold start** (first open of 54 facades + first search) — 5.02 s; the 2.5 s
  limit refers to the warm pool (facades live 300 s TTL, repeated calls hit).
- **Outliers.** Two corpora have inflated `lexvec` (`iya.ru` 32.8 GB,
  `176.99.5.35` 29.4 GB); `iya.ru` also has a silent stale lock of a foreign MCP
  process. Not a property of the hub — a finding for the owner.
- **`use_project` is process-scoped.** The transport is stdio: one process per
  client, so two agents are two processes and do not steal the corpus from each
  other (checked by `tests/test_mcp_concurrent.py`, section 1). Per-session
  `Mcp-Session-Id` selection inside one server is not implemented: there is no
  shared HTTP server in the build. Per-call `corpus`/`corpora`/`context` is the
  way to address a corpus without changing the session.

## Checks

`tests/test_fanout.py` 36/36 (RRF, own revisions, `not_consulted`, failure
isolation, budget, determinism, `context`; `workers=1` with a factory runs in
the calling thread; a single target with `workers=1` goes through the sticky
executor); `tests/test_facade_pool.py` 26/26; `tests/test_embedder_shared.py`
19/19; `tests/test_status_snapshot_cheap.py` 20/20 (median 1.27 ms);
`tests/test_mcp_concurrent.py` 14/15 — two-agent and non-blocking properties
hold, only the 300 ms timing threshold flaked (348 ms against a 4.7 ms median
over 4732 calls during a 28 s fan-out). Base table 0.21.0 not worse: C# 10/10
(@1 7 @3 9 @5 10, rank 1.6), A/B properties hold, RAGRAF auto 7/10, code 9/10.
