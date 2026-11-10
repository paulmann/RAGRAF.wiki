# index_status

Revision state, coverage, degradation, journal size.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_index_status` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query index_status …` |

## Parameters

This operation takes no parameters.

## What it returns

Result keys visible in the code: `coverage`, `drift`, `edge_kinds`, `embedding_model`, `graph_compute`, `lexvec`, `project`, `quality`, `rev`, `root`, `stages`, `storage`, `vector_available`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `index_status`.

## Around this group

← this is the first operation of the group

→ next in the group: [`compact`](op-compact)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_index_status` in `src/ragraf/facade.py:2705` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
