# routes

Routes and entry points: registrations and markup links (P1-3).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_routes` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query routes …` |

## Why it exists

The registry is filled during indexing by the PHP, HTML and JavaScript extractors, and the kind of entry point is named in the field `kind`: `route` is registered in code (`Route::post('/x')`), `endpoint` is a file mentioned as an address (`action=`, `src=`, `fetch(...)`, a server-side include). These are different degrees of trust, and putting them in one list without a mark would merge them.

## What it solves

- See which routes exist and which handlers serve them.
- Find files that are addresses rather than registered routes.
- Keep the two kinds apart by the `kind` field.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query routes
```

The same call through MCP: `ragraf_routes()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "routes",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": [
  {
   "route": "php/order.php",
   "method": "",
   "node_id": "07e25ac8d1ba8f301324ba81dc21b096f5796532",
   "evidence_path": "web/order.php",
   "evidence_line": 26,
   "kind": "endpoint"
  }
 ],
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `path` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `by_kind`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `by_kind`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `entrypoints`, `search_multi` |

```mermaid
flowchart TD
  Start[query routes]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: entrypoints search_multi]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Body
  Body --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `routes`.

## Around this group

← previous in the group: [`class_usage`](op-class_usage)

→ this is the last operation of the group

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_routes` in `src/ragraf/facade.py:7903` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_routes`, `src/ragraf/facade.py:7903`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
