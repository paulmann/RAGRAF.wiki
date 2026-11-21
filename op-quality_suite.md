# quality_suite

Index check suite: chunk size, signatures, vector, mode, breakdown.

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `quality-loop` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_quality_suite` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query quality_suite …` |

## Why it exists

The question "can this index be trusted" used to be answered by the numbers in `index_status.quality`, which could not be SAVED and compared with the previous run: every call computed afresh and showed only the current figure. So "worse after the edit" was found by eye, and a truncated signature or an oversize chunk was found by accident.

## What it solves

- Measure the index against a fixed set of checks and write the run down.
- Compare two runs, including on a copy of the journal, without a live facade and without a licence.
- Get a deterministic answer: two runs on an unchanged index give the same `digest`, because the measurement holds neither time nor duration; the journal row number differs and lives in `result.run.id`.

## How to use it

Command line: `ragraf -p <config> query quality_suite`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query quality_suite
```

The same call through MCP: `ragraf_quality_suite()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `label` | `str` | `''` |
| `record` | `bool` | `True` |
| `session` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `cases`, `checks`, `findings`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `quality_mod.run` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work; the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `cases`, `checks`, `findings`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query quality_suite]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[quality_mod.run]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate -- open --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `quality_suite`.

## Around this group

← previous in the group: [`quality_trace`](op-quality_trace)

→ next in the group: [`quality_diff`](op-quality_diff)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_quality_suite` in `src/ragraf/facade.py:9165` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_quality_suite`, `src/ragraf/facade.py:9165`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
