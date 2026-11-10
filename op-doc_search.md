# doc_search

Search across document chunks: the fact, its address, its provenance.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | community — works without a licence |
| **Capability** | `documents` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_search` · read-only · idempotent · requires `query` |
| **CLI** | `ragraf -p <config> query doc_search …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | required |
| `limit` | `int` | `20` |
| `kind` | `str \| None` | `None` |
| `doc` | `str \| None` | `None` |
| `with_text` | `bool` | `True` |
| `text_width` | `int` | `240` |
| `asof` | `str \| None` | `None` |
| `include_superseded` | `bool` | `False` |

## What it returns

Result keys visible in the code: `asof`, `count`, `doc_hits_before_filter`, `filtered_by_validity`, `hits`, `include_superseded`, `query`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_search`.

## Around this group

← this is the first operation of the group

→ next in the group: [`doc_get`](op-doc_get)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_search` in `src/ragraf/facade.py:5822` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
