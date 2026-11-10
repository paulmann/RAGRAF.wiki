# slice

Structural slice: nodes + edges + lines, WITHOUT function bodies (FT-19).

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_slice` · read-only · idempotent · requires `fqn` |
| **CLI** | `ragraf -p <config> query slice …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `fqn` | `str` | required |
| `direction` | `str` | `'back'` |
| `limit` | `int` | `200` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

Result keys visible in the code: `direction`, `evidence`, `node_count`, `nodes`, `note`, `target`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `slice`.

## Around this group

← previous in the group: [`impact`](op-impact)

→ next in the group: [`edge_evidence`](op-edge_evidence)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_slice` in `src/ragraf/facade.py:3747` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
