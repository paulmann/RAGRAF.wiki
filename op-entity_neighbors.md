# entity_neighbors

An entity's neighbours in the document graph: each with the address of its citation.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `doc-graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_entity_neighbors` · read-only · idempotent · requires `entity` |
| **CLI** | `ragraf -p <config> query entity_neighbors …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `entity` | `str` | required |
| `depth` | `int` | `1` |
| `kind` | `str` | `'entity'` |
| `limit` | `int` | `50` |
| `asof` | `str \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `entity_neighbors`.

## Around this group

← previous in the group: [`doc_ocr`](op-doc_ocr)

→ next in the group: [`doc_relations`](op-doc_relations)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_entity_neighbors` in `src/ragraf/facade.py:5628` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
