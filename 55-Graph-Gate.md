# 55 · Graph Gate — the graph walk runs only for the kind of question that needs it

> Idea `graph-justification-gate`, 7/10 (Pro, query-router). Module
> `src/ragraf/routing.py` (`question_kind`, `graph_gate`, `walk_direction`);
> operation `route_question(question, entity="")` (CLI `--entity`, MCP
> `ragraf_route_question`); measurement `tools/bench_graph_gate.py` over
> `tools/data/graph_gate_conbat.json`; check `tests/test_graph_gate.py`
> (67 properties); document `docs/03_implementation/GRAPH-GATE.md`.

## Why

A graph walk is the expensive channel (latency ×2.3 in the source
measurement; worse than flat RAG by 13–17 % on single-fact questions and
better by 4.5 % on multi-hop). «Graph just in case» loses quality and time.
So before the graph channel the question is classified by a rule, not a
setting and not a model.

## Rule (`routing.py`)

| Kind | Words | Graph channel | Answer |
|---|---|---|---|
| `single_fact` | no chain or summary sign (where, what, literal) | **skipped**: `graph_skipped.reason = "single fact, chain length 0"`, ops empty | flat hybrid `search` |
| `chain` | «кто вызывает», «кого вызывает», «через кого», «цепочк…», «путь вызов…», «многошаг», callers/callees | **used**: `walk: true`, `hop_budget: 3`, ops `callers`/`callees`/`impact` | walk the call graph from `entity`: path length and nodes |
| `summary` | «сводк…», «обзор», «подсистем…», «архитектур…», «из чего состоит», «какие модули» | **used**: `walk: false`, `hop_budget: 0`, ops `communities`/`repo_map` | corpus overview, no edge walk |

`mode` and `plan` of the classifier are unchanged; the gate adds
`question_kind` and `graph`.

## Response of `route_question`

- `result.question_kind`, `result.graph` (decision, reason, hop_budget, ops,
  channel, walk);
- `single_fact` — top-level `graph_skipped: {reason, kind}`; `graph.walk` is
  null; passing `entity` still does not walk;
- `chain` + `entity` — `graph.walk = {entity (resolved fqn), found,
  direction (callers|callees), hop_budget: 3, path_length, count, nodes:
  [{fqn, name, kind, path, level, edge_kind, provenance, confidence}]}`; levels
  beyond the hop budget are excluded, and a `limits` line names the walk
  («обход графа: направление, узлов N, длина пути L»);
- `chain` without `entity` or with an unknown symbol — `walk.found=false`
  with the reason named (`entity не задан` / «символ не найден: …»); the route
  itself stays `found=true`;
- `summary` — `walk` null, `graph_skipped` absent.

The walk is the same `_bfs` as `callers` (confidence floor, evidence per step,
deterministic order); direction «кого вызывает»/callees → `callees`, otherwise
`callers`.

## Measurement (CONBAT, 10 questions of three types, rev-0024)

`tools/bench_graph_gate.py`, by type (not an overall average):

| Type | n | gate correct | flat top-1 | flat ms | graph | graph ms | decision ms |
|---|---|---|---|---|---|---|---|
| `single_fact` | 4 | 4/4 | 4/4 | 425 | not called (4/4 skipped) | 0 | 1.1 |
| `chain` | 3 | 3/3 | 2/3 | 365 | target reached 3/3, mean hop 1.3 | 41 | 41 |
| `summary` | 3 | 3/3 | — | 173 | channel named 3/3 | 0.2 | 0.2 |

On a chain the graph channel is both more accurate (3/3 vs 2/3) and cheaper
to run than the flat search (41 vs 365 ms); on a single fact the gate keeps the
graph out and flat search gives top-1 4/4; a summary gets the named community
channel instead of an edge walk.

## Along the way: `mode=code` candidate pool

The §4a base caught a neighbouring defect: `search mode=code` fetched only
`limit*3` candidates before the material filter, so documents about the same
words crowded the code out (R10 returned 2 hits instead of 3). `mode=code` now
uses the chunk-kind filter's pool (`max(limit*20, 200)`): RAGRAF `code` found
8/10 → 9/10 (R08 found, R10 back at rank 3), `auto` unchanged (6/10, mean
4.83); check `tests/test_search_code_fetch.py` (6 properties).

## Surface and contract

New parameter `entity` on `route_question` (facade, CLI `--entity`, MCP schema
`ragraf_route_question`). Counts unchanged: 119 operations, 126 tools, 28
subcommands, 34 capabilities; fingerprint `9f410a2a1030`; contracts pinned by
the owner. `tests/test_graph_gate.py` 67/67; `tests/test_routing.py` 28/0.
