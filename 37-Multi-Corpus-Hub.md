# 37 · Multi-Corpus Hub — one call across many corpora, one model for the process

> Verified on the 0.28.0 tree (idea `multi-corpus-hub`, 9/10; implemented by the
> 11.12.2026 assignment). The `fanout` one-worker fix and the measurement notes
> go to the next release. Document `docs/03_implementation/MULTI-CORPUS-HUB.md`.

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
- **One embedding model per process** `embeddings.py`: `_MODELS` / `_LOADING`
  keyed by `(model_name, cache_dir)`; the first thread builds the model, the
  others wait on an event.
- **Corpus as a call argument** `mcp_server.py`: `corpora` → `corpus` →
  `context` in `_corpus_selection`; the choice lives for the handler only and
  does not change the session. The MCP dispatcher is a `ThreadPoolExecutor`:
  a long fan-out does not hold the fast call behind it.
- Machine-level JVM gate (`joern_server.py`), indexing slots queue
  (`indexqueue.py`, 2 runs per machine), `ensure_all --stale-only`.
- **Fixed in this pass**: `fanout.search` with `workers < 8` created its own
  `ThreadPoolExecutor` per call; with `workers=1` the pooled facade opened in an
  ephemeral thread and died with it. `workers=1` now runs in the calling thread.

## Acceptance measured on 19.12.2026

Set: 54 corpora with a revision and an existing root; five corpora over 5 GB are
excluded and named (`iya.ru` lexvec 32.8 GB, `176.99.5.35` 29.4 GB, `BWO` graph
24.6 GB, `iya-platform` 6.7 GB, `revoap.com` 7.1 GB); one search on `iya.ru`
alone takes 21–34 s.

| Check | Limit | Measured | Result |
|---|---|---|---|
| 54 corpora, fan-out, 8 threads, warm pool | ≤ 2.5 s | 1.56 s (52 of 54 answered; 2 in `not_consulted`) | yes |
| same, cold pool (opening 54 facades) | — | 5.07 s | boundary |
| 108 corpus tasks (two warm passes) | ≤ 5 s | 3.15 s (29.1 ms per task) | yes |
| 100 separate single-corpus calls, 8 client threads | ≤ 5 s | 9.63 s, 0 errors | no — see below |
| all corpora open (process working set) | ≤ 1.2 GB | 993.5 MB (631 MB after warm-up, +362 MB for 54 facades) | yes |
| second `index_status` (snapshot) | ≤ 5 ms | 0.41 ms median | yes |
| unknown corpus bait | in `not_consulted` | `unknown_corpus` | yes |
| `check_stale=True` on the same stale corpora, 4 s budget | — | 10.2 s, budget exhausted, 33 in `not_consulted` | boundary |

## Boundaries named by numbers

- **100 separate single-corpus calls across 8 client threads — 9.63 s.** The
  facade belongs to the thread; the client threads see different corpora and
  each opens its own facade (~10 ms each, 100 opens + 100 searches in 8 threads).
  The 5 s limit holds on the fan-out path (54 corpora in one call) and on a hot
  pool with persistent threads, not on this pattern.
- **`check_stale=True` on stale corpora — 10.2 s.** Proving freshness of a
  lagging corpus means a full rescan of its files; the 4 s budget honestly cuts
  the pass and names 33 corpora `budget_exhausted`. A plain search with
  `check_stale=False` is 1.56 s.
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

`tests/test_fanout.py` 34/34 (RRF, own revisions, `not_consulted`, failure
isolation, budget, determinism, `context`, and the new `workers=1` runs in the
calling-thread property); `tests/test_facade_pool.py` 26/26;
`tests/test_embedder_shared.py` 19/19; `tests/test_status_snapshot_cheap.py`
20/20 (median 1.27 ms); `tests/test_mcp_concurrent.py` 14/15 — two-agent and
non-blocking properties hold, only the 300 ms timing threshold flaked (348 ms
against a 4.7 ms median over 4732 calls during a 28 s fan-out). Base table 0.21.0
not worse: C# 10/10 (@1 7 @3 9 @5 10, rank 1.6), A/B properties hold, RAGRAF
auto 7/10, code 9/10.
