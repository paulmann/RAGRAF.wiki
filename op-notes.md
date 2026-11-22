# notes

Reading notes: by task and/or by a substring of the text.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_notes` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query notes …` |

## Why it exists

Notes are the knowledge that lives between sessions: `note` writes one, and this operation reads them back by task, by a substring of the text, or by both. What comes back is not a fact of the code — the index does not verify it — so every record carries its author, its time and its task, and the field `source` says `note`.

## What it solves

- Recover what was decided in an earlier session.
- Read only the notes of the current task.
- Find a note by a fragment of its text.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query notes
```

The same call through MCP: `ragraf_notes()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "notes",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": [],
 "limits_count": 1
}
```

The call succeeded and the answer is empty: `found` is false. An empty answer is a normal state of the corpus, not a failure of the operation.


## Parameters

| Name | Type | Default |
|---|---|---|
| `task` | `str \| None` | `None` |
| `query` | `str \| None` | `None` |
| `limit` | `int` | `50` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `source`, `suggest`, `total`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `note`, `source`, `suggest`, `total` into the answer envelope |
| Empty answer | yes, and names where to go instead: `note` |

```mermaid
flowchart TD
  Start[query notes]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: note]
  Out[envelope with result]
  Start --> Body
  Body --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `notes`.

## Around this group

← previous in the group: [`note`](op-note)

→ next in the group: [`task_set`](op-task_set)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_notes` in `src/ragraf/facade.py:5405` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_notes`, `src/ragraf/facade.py:5405`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
