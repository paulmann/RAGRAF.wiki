# 31 · Graph Coverage — the limit of the evidence in the answer itself

> Ready after **0.25.0** (idea `graph-coverage-report`). Operation
> `graph_coverage`, tool `ragraf_graph_coverage`, capability `graph-coverage`
> (enterprise, 8/10). Module `src/ragraf/graph_coverage.py`; field `coverage`
> in `callers`, `callees`, `impact`.

## Why

An answer built on the graph sounds certain even when the graph knows only part
of the targets: an edge to an external stub (`kind='external'`) is a call whose
name is known but whose definition is not in the corpus. Measured on rev-1982:
**123 144** call edges, **85 956** of them to external stubs — resolved share
**30.2 %**. "42 links" without that share reads as the full picture.

## What is counted

`graph_coverage.compute` (`src/ragraf/graph_coverage.py:54`) reads the active
revision only and counts:

| Field | Meaning |
|---|---|
| `symbols` | extracted code entities: function, method, class, namespace, property, route_node (no file/external/css) |
| `external_stubs` | placeholder nodes for external names |
| `calls.total` | call edges: `calls`, `calls_heuristic`, `calls_builtin` |
| `calls.resolved` | leading to an extracted entity |
| `calls.to_external` | leading to an external stub (no definition in the corpus) |
| `calls.missing_target` | leading to a missing node — a data defect, shown as a number |
| `resolved_share` | `resolved / total`; `null` with a reason when there are no call edges |
| `complete` | true only when every call edge leads to an extracted entity |
| `unresolved_names`, `unresolved_examples` | how many names lack a definition and which are called most |
| `capability` | `full` / `degraded` of the active revision |

Cached per (connection, revision): revision data is immutable, the ~60–70 ms
query is paid once per revision.

## Where the field stands

`callers`, `callees` (`_graph_walk`) and `impact` (symbol branch) carry
`coverage` in the envelope — for a non-empty result, an empty one and an unknown
symbol alike. The table branch of `impact` answers `{known: false, reason:
"table target: the schema link graph, not the code graph"}`. When the evidence
cannot be computed (module absent in this build, broken connection, no
revision) the field is `{known: false, reason: ...}` — never silently missing.
The standalone operation `graph_coverage`
(`src/ragraf/facade.py:12653`) returns the same report.

## Boundaries

* Call edges are counted; the document graph (`dependents`, `stale_cascade`)
  and database schema links are other layers and are not part of this number.
* Names in corpus text without call edges are not inventoried — they are not
  graph entities.
* The share is a property of the revision, not of the answer; that is why it is
  cached per revision.
* The brief CLI text output does not print the field — it lives in the JSON
  envelope and in MCP.

## Checks

`tests/test_graph_coverage.py` — 19 properties: full coverage (share 1.0,
`complete`), an external stub lowers the share and names the stub, an edge to a
missing node sets `missing_target`, `calls_heuristic` counts while
`contains`/`defines` do not, an external stub sharing a name with an extracted
symbol stays external (bait), no call edges gives `null` with a reason, unknown
revision and broken connection give `known: false` with a reason, cache keyed
by (connection, revision) and revision isolation (bait), `symbols` excludes
file/external/css, top-5 examples and distinct name count. Live rev-1982:
`graph_coverage` and `callers` carry `coverage` with `resolved_share 0.302`,
`symbols 5428`, `unresolved_names 2077`.
