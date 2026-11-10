# dependents

What relied on a fact: direct and transitive dependencies along the edges.

| | |
|---|---|
| **Group** | [Provenance and staleness](04-Operations-Reference#provenance-and-staleness) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `provenance` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_dependents` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query dependents …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `fact` | `str` | `''` |
| `locator` | `str` | `''` |
| `depth` | `int` | `3` |
| `include_stated` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Provenance and staleness** group is stated once, on the [reference page](04-Operations-Reference#provenance-and-staleness). It is a sentence about the group, so it is not repeated here as if it were a sentence about `dependents`.

## Around this group

← previous in the group: [`doc_asof`](op-doc_asof)

→ next in the group: [`stale_cascade`](op-stale_cascade)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Provenance and staleness](04-Operations-Reference#provenance-and-staleness)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_dependents` in `src/ragraf/facade.py:6208` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
