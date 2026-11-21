# impact

What a change will touch. Proven and heuristic links kept apart (FT-18).

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_impact` · read-only · idempotent · requires `target` |
| **CLI** | `ragraf -p <config> query impact …` |

## Why it exists

A change is not safe because the file compiles: it touches files, symbols, tables, routes and tests that are known through edges of different strength. The operation answers what will be affected and keeps proven links apart from heuristic ones, so "affected" is readable as fact or as conclusion.

## What it solves

- Estimate the blast radius of a change before making it.
- See affected tables and routes, not only code symbols.
- Distinguish proven impact from inferred impact.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query impact --target src/app/utils.py:digest
```

The same call through MCP: `ragraf_impact(target=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "impact",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "target": "src/app/utils.py:digest",
  "mode": "full",
  "affected_files": [],
  "stated": [],
  "derived": [],
  "affected_count": {
   "stated": 0,
   "derived": 0
  },
  "edge_kinds": [],
  "heuristic_share": 0.0,
  "heuristic_budget_percent": 80,
  "confidence_threshold": 0.5,
  "hidden_by_confidence": 0,
  "evidence": {
   "total": 0,
   "counts": [],
   "confirmed": 0,
   "derived": 0,
   "derived_share": 0.0,
   "confirmed_share": 0.0
  }
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `target` | `str` | required |
| `mode` | `str` | `'full'` |
| `depth` | `int` | `3` |
| `limit` | `int` | `500` |
| `answer` | `bool` | `False` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

Result keys visible in the code: `affected_count`, `affected_files`, `confidence_threshold`, `derived`, `edge_kinds`, `evidence`, `heuristic_budget_percent`, `heuristic_share`, `hidden_by_confidence`, `mode`, `stated`, `target`.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`, `target_external`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `evidence_mod.summarize` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `suggest`, `target_external` into the answer envelope |
| Empty answer | yes, and names where to go instead: `symbol`, `search`, `live_read` |

```mermaid
flowchart TD
  Start[query impact]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[evidence_mod.summarize]
  Found{found}
  Empty[empty result + suggest: symbol search live_read]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `impact`.

## Around this group

← previous in the group: [`callees`](op-callees)

→ next in the group: [`slice`](op-slice)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_impact` in `src/ragraf/facade.py:3861` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_impact`, `docs/02_architecture/ARCHITECTURE.md:460`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
