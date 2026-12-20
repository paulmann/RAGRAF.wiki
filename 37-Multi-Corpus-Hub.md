# 37 · Multi-Corpus Hub — one call across many corpora, one model for the process

> Idea `multi-corpus-hub`, 9/10; implemented by the 11.12.2026 assignment;
> acceptance measured on 19.12.2026 (three `fanout` fixes in the same pass);
> slice 4 (20.12.2026) moved the freshness check out of the search threads;
> slice 5 (20.12.2026) cached the shared glossary parse per process. The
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
- **Cheap freshness by fingerprint**: `check_stale` (default on) proves
  freshness from the input fingerprint (`watch.quick_check`, no file reads):
  matched → `stale=false`; not proven → `stale=true` with the reason and a
  limits note; the exact check stays with `op_freshness` of the corpus.
- **One embedding model per process** `embeddings.py`: `_MODELS` / `_LOADING`
  keyed by `(model_name, cache_dir)`; the first thread builds the model, the
  others wait on an event.
- **Corpus as a call argument** `mcp_server.py`: `corpora` → `corpus` →
  `context` in `_corpus_selection`; the choice lives for the handler only and
  does not change the session. The MCP dispatcher is a `ThreadPoolExecutor`:
  a long fan-out does not hold the fast call behind it.
- Machine-level JVM gate (`joern_server.py`), indexing slots queue
  (`indexqueue.py`, 2 runs per machine), `ensure_all --stale-only`.

## Fixed in this pass (three `fanout` defects)

1. `fanout.search` with `workers < 8` spawned its own `ThreadPoolExecutor` per
   call; with `workers=1` the pooled facade lived in an ephemeral thread and
   died with it.
2. A single-corpus target bypassed the sticky workers; a single target and
   `workers=1` now go through the sticky executor (multi-target `workers=1`
   still runs sequentially in the calling thread). 100 separate single-corpus
   calls across 8 client threads — 9.63 s → **3.48 s**.
3. `check_stale=True` used to run the full content hash per corpus inside the
   fan-out (13.0 s on 54, budget exhausted, 34 not consulted). It now uses the
   cheap fingerprint check: `stale=false` only on proof, otherwise `stale=true`
   with the reason; 54 corpora with `check_stale=True` — **4.28 s**, 12 not
   consulted.

## Slice 4 — freshness check outside the search pool (20.12.2026)

Measured on the same set the same day: `check_stale=True` took **5.60 s** against
the 4 s budget and left **12** corpora in `not_consulted` (`budget_exhausted`).
Profile (`.work/profile-qc.py`): freshness costs ~4.1 s in total over the set
(`rdpmon` 1.1 s, `GIT` 0.9 s, `a.batteryservice.ru` 0.5 s); on the 8 sticky
threads the `crc32` binding put the heavy corpora into one thread, so the queue
behind it never started. And the walk itself was the slow part: `glob_match`
called once per pattern per file — 967,363 calls on one tree (1.25 s of 2.35 s
under profiler).

Done:

1. `util.matches_any` / `util.prune_dir` compile the whole pattern set into ONE
   regex with a group per pattern (cached per set; `util.py:287`, `:307`,
   `:319`, `:339`). Alternation is tried left to right, so "first match" is the
   same one; equivalence to the per-pattern loop is pinned by
   `tests/test_exclude_defaults.py` section 6. One tree's walk: **2.35 → 1.23 s**
   under profiler.
2. `fanout.py:479` — `_FreshnessRun`: the check runs in daemon threads outside
   the sticky pool, in parallel with the search; a corpus is queued ONLY after
   its search succeeded (a `no_index` corpus — the 6.4 s `sysadministrator.ru`
   walk — is never checked); the queue closes at the deadline, so tails do not
   outlive the call. An unfinished check is `stale=true` with a budget reason
   and the corpus keeps its hits; `stale=false` only on a matching fingerprint.

| | before | after |
|---|---|---|
| `check_stale=True`, 54 corpora | 5.60 s | **4.02 s** (`used_ms` 4016) |
| `budget_exhausted` | 12 | **0** |
| `not_consulted` total | 13 | **2** (missing root, `no_index`) |
| checks decided by the deadline | — | 49 of 52 (3 honest `stale=true` by budget) |

## Slice 5 — cold start: shared glossary parsed once per process (20.12.2026)

Measured the same day: a cold `fanout` over 54 corpora took **5.03 s** against
1.88 s warm. Profiling: opening a facade is cheap (24 facades in 8 threads in
0.20 s, median 40 ms), but the first `op_search` on a fresh facade spent ~115 ms
of ~155 ms in `glossary.load()` — the product-wide glossary YAML was parsed
again by every pool facade (54 times per process, ~5.3 s of process time).

Done: `glossary.load()` caches the parsed glossary per process by
`(path, size, mtime_ns)` under a lock; an edited file gets a new key and drops
the stale entry; errors (missing file, broken YAML) are not cached. `Entry` is
frozen and `expand` is read-only, so sharing is safe.

| | before | after |
|---|---|---|
| cold `fanout`, 54 corpora | 4.97–5.03 s | **3.15 s** |
| first `op_search` on a new facade | 155 ms | **39 ms** (warm 25 ms) |
| median `elapsed_ms` of the cold pass | 342 ms | **169 ms** |

What remains of the cold start: the embedding model load on the first search
(~1.5 s for the first wave of 8 threads) and the first touch of 52 corpora; the
2.5 s limit still refers to the warm pool.

## Acceptance measured on 19.12.2026

Set: 54 corpora with a revision and an existing root; five corpora over 5 GB are
excluded and named (`iya.ru` lexvec 32.8 GB, `176.99.5.35` 29.4 GB, `BWO` graph
24.6 GB, `iya-platform` 6.7 GB, `revoap.com` 7.1 GB); one search on `iya.ru`
alone takes 21–34 s.

| Check | Limit | Measured | Result |
|---|---|---|---|
| 54 corpora, fan-out, 8 threads, warm pool, `check_stale=False` | ≤ 2.5 s | 1.83 s (52 of 54 answered; 2 in `not_consulted`) | yes |
| same, cold pool (opening 54 facades + first search) | — | **3.15 s** (slice 5; was 4.97–5.19 s) | boundary; 2.5 s limit is for the warm pool |
| 108 corpus tasks (two warm passes) | ≤ 5 s | 3.70 s (34.3 ms per task) | yes |
| 100 separate single-corpus calls, 8 client threads | ≤ 5 s | 3.48 s, 0 errors | yes |
| all corpora open (process working set) | ≤ 1.2 GB | 897.4 MB (631 MB after warm-up, +266 MB for 54 facades) | yes |
| second `index_status` (snapshot) | ≤ 5 ms | 0.48 ms median | yes |
| unknown corpus bait | in `not_consulted` | `unknown_corpus` | yes |
| `check_stale=True` (default), 54 corpora, 4 s budget | — | **4.02 s** (slice 4; was 4.28–5.60 s), `budget_exhausted` **0** (was 12) | yes |

## Boundaries named by numbers

- **`check_stale=True` — 4.02 s on 54 corpora at a 4 s budget (slice 4).**
  Search (1.84 s) and the cheap fingerprint check run in parallel; by the
  deadline 49 checks of 52 are decided, three report `stale=true` with a budget
  reason and keep their hits. There is NO full file rescan inside the fan-out:
  `stale=true` means "freshness NOT proven by the fingerprint"; the exact check
  and reason come from the corpus's `op_freshness`. A fresh corpus by
  fingerprint is `stale=false`.
- **Cold start** (first open of 54 facades + first search) — 3.15 s after
  slice 5 (was 4.97–5.19 s; the glossary cache removed ~1.8 s). What remains is
  the embedding model load (~1.5 s of the first wave) and the first touch of the
  corpora; the 2.5 s limit refers to the warm pool (facades live 300 s TTL).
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

`tests/test_fanout.py` 48/48 (RRF, own revisions, `not_consulted`, failure
isolation, budget, determinism, `context`; `workers=1` with a factory runs in
the calling thread; a single target with `workers=1` goes through the sticky
executor; fresh corpus `stale=false`, stale corpus `stale=true` with the reason
and a limits note; section 11: a slow check does not hold the answer past the
budget, no `budget_exhausted`, a fast corpus is proven while a slow one is not);
`tests/test_exclude_defaults.py` 29/29 (section 6: compiled pattern set equals
the per-pattern loop); `tests/test_glossary_terms.py` 40/40 (section 8:
glossary parse cached per process — same object, edit re-parsed, error not
sticky, different paths are separate entries); `tests/test_facade_pool.py` 26/26;
`tests/test_embedder_shared.py` 19/19; `tests/test_status_snapshot_cheap.py`
20/20 (median 1.27 ms); `tests/test_mcp_concurrent.py` 15/15 in the slice-2 run
(two-agent and non-blocking properties hold; the 300 ms timing threshold
occasionally flakes on other runs — 348–386 ms against a 4–5 ms median over
thousands of calls). Base table 0.21.0 not worse: C# 10/10 (@1 7 @3 9 @5 10,
rank 1.6), A/B properties hold, RAGRAF auto 7/10, code 9/10.
