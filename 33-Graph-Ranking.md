# 33 · Graph Ranking — PageRank and PPR over the code graph

> Ready after **0.26.0** (idea `graph-ranking-ppr`). Operation `ranking`,
> tool `ragraf_ranking`, capability `graph-ranking` (enterprise, 8/10). Module
> `src/ragraf/graph_rank.py`.

## Why

PageRank over the call graph was computed inside `repo_map` for the file map,
but neither PageRank nor its personalized variant was exposed. "Where to start
reading this node" and the priority for `impact` are answered by personalized
PageRank (PPR): the importance mass starts at the named symbols and spreads
along the links.

## What the operation does

`ranking` (`src/ragraf/facade.py:12705`):

| Parameter | Meaning |
|---|---|
| `seeds` | names/fqn separated by commas → PPR from them; empty → global PageRank |
| `limit` | how many nodes in the top (default 20, max 500) |
| `reverse` | `false` — along outgoing links (whom the seed calls); `true` — along incoming links (who calls the seed) |
| `damping` | 0 < d < 1 (default 0.85) |
| `iterations` | 1..200 (default 30) |

The computation (`src/ragraf/graph_rank.py:118`, `personalized`): the restart
distribution is uniform over the SET of seeds (duplicates collapse), dangling
nodes push their mass into the restart vector, scores are normalized to 1. The
top (`src/ragraf/graph_rank.py:168`, `rank`): score descending, ties broken by
`node_id`; by default only symbol nodes with a path (class, function, method) —
external stubs (`python:print`) do collect mass, but "start reading with
python:print" would be advice about someone else's library
(`filter: "symbols"`; `symbols_only=False` in the module returns the whole
graph).

**Engines.** `torch` (sparse matrix, like `graph_algo.pagerank`) and pure
Python (the same mass transfer). Torch is used when available; otherwise Python
with the reason in `status.backend`/`status.reason`. Which one ran is in
`status`, not guessed.

## Live measurement (rev-1992, torch-cpu)

* `ranking --seeds stable_id --top 4`: `src/ragraf/util.py:stable_id` 0.4977 →
  `src/ragraf/compute.py:encode` 0.0705 → `src/ragraf/compute.py:GpuUnavailable`
  0.0161 → `src/ragraf/compute.py:load` 0.0067; computation 1.16 s, 3.3 s with
  process start.
* `ranking --top 3` (global, `filter: "symbols"`):
  `tests/test_quality_loop.py:execute` 0.0047,
  `tests/test_catalog_aborted_run.py:field` 0.0021, `admin/static/app.js:t`
  0.0020. Before the filter the top was taken by external stubs (`python:print`
  0.0298, `python:str` 0.0239, `python:get` 0.0192).
* Graph: 9051 nodes, 123 095 traversal edges.

## Boundaries

* The code graph only (`graph_algo.load_graph`: calls, hierarchy, imports).
  The document graph (PPR over `docgraph`) is another layer and is not part of
  the operation.
* Search ranking is untouched: `search` answers do not depend on `ranking`.
* Scores are comparable within one revision; between revisions the graph and
  the total mass change.
* The torch GPU (`cuda`) mode is not requested: the engine runs on CPU and says
  `device: cpu`.

## Checks

`tests/test_graph_rank.py` — 19 properties: global PageRank on a diamond,
unsuccessful bait (an unrelated component gets zero in PPR), an isolated seed
holds all mass, duplicate seeds do not change the distribution (bait), `reverse`
flips the direction, dangling nodes keep the mass, empty graph, scores sum to 1,
determinism, torch and Python engines agree (tolerance 1e-3), top order and tie
by `node_id`, unknown seed goes to `unresolved_seeds`.
