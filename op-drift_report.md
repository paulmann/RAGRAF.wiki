# drift_report

Journal of divergences.

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_drift_report` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query drift_report …` |

## Why it exists

An index and the code drift apart silently: files are edited, symbols move and edges point at what is no longer there. This operation reads the drift ledger — the files, symbols and affected edges — and the session-start hook reads the whole ledger, so the discrepancies are taken into account before any conclusion is drawn (docs/02_architecture/ARCHITECTURE.md:631).

## What it solves

- See what moved between the index and the code, and since when.
- Read the ledger at the start of a session, before quoting any fact from the index.
- Separate an acknowledged delta from an open one.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query drift_report
```

The same call through MCP: `ragraf_drift_report()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "drift_report",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": [],
 "limits_count": 2
}
```

The call succeeded and the answer is empty: `found` is false. An empty answer is a normal state of the corpus, not a failure of the operation.


## Parameters

| Name | Type | Default |
|---|---|---|
| `since` | `int \| None` | `None` |
| `limit` | `int` | `500` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`, `summary`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.loads` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `suggest`, `summary` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query drift_report]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.loads]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `drift_report`.

## Around this group

← previous in the group: [`preflight`](op-preflight)

→ next in the group: [`drift_ack`](op-drift_ack)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_drift_report` in `src/ragraf/facade.py:6884` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_drift_report`, `docs/02_architecture/ARCHITECTURE.md:468`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
