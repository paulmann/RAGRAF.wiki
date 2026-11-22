# callers

Who calls it.

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_callers` · read-only · idempotent · requires `fqn` |
| **CLI** | `ragraf -p <config> query callers …` |

## Why it exists

Before changing a function, the question is who depends on it, and a list of names is not enough: a binding by name and a call resolved by full name are different strengths of evidence. Stage 10 made the confidence threshold an argument of this call, and the answer names the default it used when the argument is absent.

## What it solves

- See who calls a symbol before changing it.
- Separate stated links from derived ones instead of reading them as one list.
- Set the confidence threshold for this call, or read from the answer which default applied.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query callers --fqn src/app/models.py:is_allowed
```

The same call through MCP: `ragraf_callers(fqn=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "callers",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "target": "src/app/models.py:is_allowed",
  "depth": 1,
  "items": [],
  "count": 0,
  "stated": 0,
  "derived": 0,
  "confidence_floor": 0.5,
  "confidence_floor_source": "default",
  "below_confidence_floor": 0,
  "name_links": [
   {
    "caller": "src/app/service.py:allowed_to_delete",
    "path": "src/app/service.py",
    "line": 16,
    "evidence": "src/app/service.py:18",
    "provenance": "derived",
    "confidence": 0.4,
    "evidence_kind": "name_inference"
   }
  ],
  "name_links_count": 1,
  "evidence": {
   "total": 0,
   "counts": [],
   "confirmed": 0,
   "derived": 0,
   "derived_share": 0.0,
   "confirmed_share": 0.0
  }
 },
 "limits_count": 4
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `fqn` | `str` | required |
| `depth` | `int` | `1` |
| `hard_only` | `bool` | `False` |
| `limit` | `int` | `200` |
| `answer` | `bool` | `False` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | nothing outside its own answer |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query callers]
  Body[operation body]
  Out[envelope with result]
  Start --> Body
  Body --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `callers`.

## Around this group

← this is the first operation of the group

→ next in the group: [`callees`](op-callees)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_callers` in `src/ragraf/facade.py:3934` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_callers`, `src/ragraf/facade.py:3934`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
