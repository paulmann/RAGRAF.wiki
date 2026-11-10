# neighbors

Neighbouring contours: a ready implementation of the same stack.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_neighbors` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query neighbors …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | `''` |
| `name` | `str` | `''` |
| `limit` | `int` | `20` |
| `per_corpus` | `int` | `5` |
| `stack` | `str \| list[str] \| None` | `None` |
| `min_shared` | `int` | `1` |
| `with_text` | `bool` | `True` |
| `verify` | `bool` | `True` |
| `kinds` | `list[str] \| None` | `None` |
| `answer` | `bool` | `False` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `neighbors`.

## Around this group

← previous in the group: [`live_read`](op-live_read)

→ next in the group: [`route`](op-route)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_neighbors` in `src/ragraf/facade.py:2532` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
