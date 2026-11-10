# search

Hybrid search: lexis + vectors (RRF), every hit with its provenance.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_search` · read-only · idempotent · requires `query` |
| **CLI** | `ragraf -p <config> query search …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | required |
| `limit` | `int` | `20` |
| `kinds` | `list[str] \| None` | `None` |
| `with_text` | `bool` | `False` |
| `text_width` | `int` | `160` |
| `answer` | `bool` | `False` |
| `mode` | `str` | `'auto'` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `search`.

**But one sentence of it is about this operation**, and it applies to every call of `search`:

> Search answers "where the text looks like the question", not "where the answer is": lexis and vectors decide, not meaning.

## Around this group

← this is the first operation of the group

→ next in the group: [`search_multi`](op-search_multi)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_search` in `src/ragraf/facade.py:4588` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
