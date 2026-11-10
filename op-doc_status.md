# doc_status

State of the document layer: statuses, reasons, budgets.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | community — works without a licence |
| **Capability** | `documents` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_status` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query doc_status …` |

## Why it exists

The document layer reports its own condition: statuses, reasons and budgets in one answer. It also names the chunks whose vector covers only part of the text (`vector_partial`), because staying silent would claim that the vector describes the whole chunk.

## What it solves

- See whether the document layer is built and how far it got.
- Find the reasons behind a partial layer instead of guessing from weak answers.
- Know how many chunks carry a partial vector.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query doc_status
```

The same call through MCP: `ragraf_doc_status()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "doc_status",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "rev_id": "rev-0002",
  "documents": 2,
  "by_status": {
   "ok": 2
  },
  "chunks": 15,
  "tokens_avg": 13.7,
  "tokens_p95": 55,
  "tokens_max": 55,
  "chunks_vector_partial": 0,
  "locator_forms": [
   "line",
   "pointer"
  ],
  "failed": [],
  "not_indexed_by_edition": []
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `doc_id` | `str \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | nothing outside its own answer |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query doc_status]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Body
  Body --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_status`.

## Around this group

← previous in the group: [`doc_get`](op-doc_get)

→ next in the group: [`doc_validate`](op-doc_validate)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_status` in `src/ragraf/facade.py:6412` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_doc_status`, `docs/03_implementation/DOCUMENT-LAYER.md:99`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
