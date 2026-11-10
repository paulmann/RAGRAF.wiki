# impact

What a change will touch. Proven and heuristic links kept apart (FT-18).

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_impact` · read-only · idempotent · requires `target` |
| **CLI** | `ragraf -p <config> query impact …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `target` | `str` | required |
| `mode` | `str` | `'full'` |
| `depth` | `int` | `3` |
| `limit` | `int` | `500` |
| `answer` | `bool` | `False` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

Result keys visible in the code: `affected_count`, `affected_files`, `confidence_threshold`, `derived`, `edge_kinds`, `evidence`, `heuristic_budget_percent`, `heuristic_share`, `hidden_by_confidence`, `mode`, `stated`, `target`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `impact`.

## Around this group

← previous in the group: [`callees`](op-callees)

→ next in the group: [`slice`](op-slice)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_impact` in `src/ragraf/facade.py:3628` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
