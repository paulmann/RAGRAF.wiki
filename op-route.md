# route

The route: where the material lives and which local index answers.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_route` · read-only · idempotent · can reach outside the machine · requires `query` |
| **CLI** | `ragraf -p <config> query route …` |

## Why it exists

Answering "where does this material live" needs no file contents and no quotations, so the operation reads neither. Its answer is candidates with the reason they were chosen, plus what the local index knows. Provenance is `registry`, not `index`, because the facts come from the project registry and the metadata map, and calling them index facts would be false.

## What it solves

- Find which corpus holds the material asked about, without reading it.
- See why each candidate was chosen.
- Keep registry facts apart from index facts by the provenance field.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query route orders table
```

The same call through MCP: `ragraf_route(query=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "route",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "query": "orders table",
  "tokens": [
   "orders",
   "table"
  ],
  "candidates": [],
  "notes_count": 2,
  "map_hits": 0,
  "corpora": 1
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | required |
| `limit` | `int` | `10` |
| `verify` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `note`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query route]
  Body[operation body]
  Out[envelope with result]
  Start --> Body
  Body --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `route`.

## Around this group

← previous in the group: [`neighbors`](op-neighbors)

→ next in the group: [`freshness`](op-freshness)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_route` in `src/ragraf/facade.py:2509` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_route`, `src/ragraf/facade.py:2509`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
