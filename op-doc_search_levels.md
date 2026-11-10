# doc_search_levels

Dual-level search: local facts and the global level in one answer.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_search_levels` · read-only · idempotent · requires `query` |
| **CLI** | `ragraf -p <config> query doc_search_levels …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | required |
| `limit` | `int` | `20` |
| `mode` | `str` | `'both'` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_search_levels`.

## Around this group

← previous in the group: [`doc_validate`](op-doc_validate)

→ next in the group: [`doc_ocr`](op-doc_ocr)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_search_levels` in `src/ragraf/facade.py:4650` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
