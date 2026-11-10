# edge_evidence

A function's edges with their evidence: kind, how it was bound, coordinate.

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_edge_evidence` · read-only · idempotent · requires `fqn` |
| **CLI** | `ragraf -p <config> query edge_evidence …` |

## Why it exists

`callers` and `callees` answer who and whom, but the proof there is one field among many, and the question "why does the index believe this link exists" needs its source. Here every edge names its kind of evidence (`cpg_call`, `signature_match`, `name_inference`), how the target was bound (`evidence_how`: fullname, name_file, own_class, name_only, fqn-name and so on), and the coordinate of the call.

## What it solves

- Check why the index believes an edge exists, instead of accepting the edge.
- See whether the named coordinate really exists in the revision: `evidence_ok` is verified against the file, because "a coordinate is present" and "a coordinate is right" are different claims.
- Read both directions in one call: `out` for what the function calls, `in` for who calls it.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query edge_evidence --fqn src/app/service.py:make_order
```

The same call through MCP: `ragraf_edge_evidence(fqn=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "edge_evidence",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "target": "src/app/service.py:make_order",
  "path": "src/app/service.py",
  "start_line": 6,
  "out": [
   {
    "direction": "out",
    "edge_kind": "calls_heuristic",
    "evidence_kind": "external_call",
    "evidence_how": "",
    "provenance": "derived",
    "confidence": 0.4,
    "path": "src/app/service.py",
    "line": 8,
    "evidence_ok": true,
    "other": "python:list",
    "other_kind": "external",
    "other_missing": false
   },
   {
    "direction": "out",
    "edge_kind": "calls_heuristic",
    "evidence_kind": "external_call",
    "evidence_how": "",
    "provenance": "derived",
    "confidence": 0.4,
    "path": "src/app/service.py",
    "line": 8,
    "evidence_ok": true,
    "other": "python:Order",
    "other_kind": "external",
    "other_missing": false
   }
  ],
  "in": [],
  "count": {
   "out": 2,
   "in": 0,
   "edges": 2
  },
  "evidence": {
   "total": 2,
   "counts": [],
   "confirmed": 0,
   "derived": 0,
   "derived_share": 0.0,
   "confirmed_share": 0.0
  },
  "kind_filter": "default",
  "kinds_allowed": [
   "calls",
   "calls_heuristic",
   "... 6 more"
  ]
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `fqn` | `str` | required |
| `kind` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

Result keys visible in the code: `count`, `evidence`, `in`, `kind_filter`, `kinds_allowed`, `note`, `out`, `path`, `start_line`, `target`.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `evidence_mod.classify`, `evidence_mod.how_of`, `evidence_mod.label`, `evidence_mod.summarize` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `callers`, `callees`, `search` |

```mermaid
flowchart TD
  Start[query edge_evidence]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[evidence_mod.classify]
  Call1[evidence_mod.how_of]
  Call2[evidence_mod.label]
  Found{found}
  Empty[empty result + suggest: callers callees search]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `edge_evidence`.

## Around this group

← previous in the group: [`slice`](op-slice)

→ next in the group: [`diff`](op-diff)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_edge_evidence` in `src/ragraf/facade.py:4056` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_edge_evidence`, `src/ragraf/facade.py:4056`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
