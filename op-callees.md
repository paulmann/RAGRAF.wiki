# callees

What it calls (the confidence threshold is a parameter, stage 10).

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_callees` · read-only · idempotent · requires `fqn` |
| **CLI** | `ragraf -p <config> query callees …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `fqn` | `str` | required |
| `depth` | `int` | `1` |
| `hard_only` | `bool` | `False` |
| `limit` | `int` | `200` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `callees`.

## Around this group

← previous in the group: [`callers`](op-callers)

→ next in the group: [`impact`](op-impact)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_callees` in `src/ragraf/facade.py:3622` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
