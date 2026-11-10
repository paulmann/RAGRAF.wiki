# neighbors

Neighbouring contours: a ready implementation of the same stack.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_neighbors` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query neighbors …` |

## Why it exists

`search` answers only inside the current corpus, and `route` says where material lies without reading it, so a function that already works in a neighbouring project on the same stack was written again: the agent could not learn that it exists. Here the search runs over the indexes of NEIGHBOURING corpora, chosen by the stack they actually use.

## What it solves

- Find an existing implementation of the same stack before writing a new one.
- Keep other corpora read-only: a neighbour is never reindexed or changed, and a stale index is flagged with its reason.
- Read each hit with its own `index_rev`, the revision of the source corpus, next to the envelope revision of the current one.
- Know where the vector is used and where it is not: it applies only where the neighbour's model matches the current one.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query neighbors order
```

The same call through MCP: `ragraf_neighbors()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "neighbors",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "query": "order",
  "name": "",
  "stack": {
   "source": "index",
   "languages": {
    "python": 5,
    "php": 3,
    "markdown": 1,
    "sql": 1,
    "toml": 1
   },
   "core": {
    "python": 5,
    "php": 3
   },
   "primary": "python",
   "shared_total": 0
  },
  "neighbors": [],
  "hits": [],
  "skipped": [],
  "totals": {
   "in_registry": 1,
   "with_index": 0,
   "matched": 0,
   "queried": 0,
   "hits": 0
  },
  "notes_count": 2
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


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

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `neighbors_mod.find`, `neighbors_mod.lang_profile` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `note`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query neighbors]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[neighbors_mod.find]
  Call1[neighbors_mod.lang_profile]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `neighbors`.

## Around this group

← previous in the group: [`live_read`](op-live_read)

→ next in the group: [`route`](op-route)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_neighbors` in `src/ragraf/facade.py:2532` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_neighbors`, `src/ragraf/facade.py:2532`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
