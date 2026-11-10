# entrypoints

Entry points and file reachability (P1-2).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_entrypoints` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query entrypoints …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `path` | `str \| None` | `None` |
| `scope` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `entrypoints`.

## Around this group

← previous in the group: [`duplicates`](op-duplicates)

→ next in the group: [`dead_code`](op-dead_code)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_entrypoints` in `src/ragraf/facade.py:7331` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
