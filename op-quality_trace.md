# quality_trace

Trace of a confirmed failure: record it, show it, replay it.

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `quality-loop` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_quality_trace` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query quality_trace …` |

## Why it exists

The suite answers whether a case fails and keeps no record of HOW it failed: the step log lives its own life and the case declaration is edited. Here a failure is stored so it can be repeated a week later — the whole case declaration, the steps, the gate decisions and the revision. There are three kinds of call and one per call: `save` (needs `case_id` and `session`), `list` (optionally by `case_id`) and `replay` (needs `trace_id`).

## What it solves

- Record a confirmed failure together with everything needed to repeat it.
- List recorded traces by case.
- Replay a trace on another revision and read the verdict as `other_rev`, not as "fixed".

## How to use it

Command line: `ragraf -p <config> query quality_trace`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query quality_trace
```

The same call through MCP: `ragraf_quality_trace()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `action` | `str` | `'list'` |
| `case_id` | `str` | `''` |
| `trace_id` | `int` | `0` |
| `session` | `str` | `''` |
| `label` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `counts`, `next_action`, `saved`, `suggest`, `trace_id`, `verdict`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `cases_mod.evaluate_one`, `cases_mod.gate_decisions`, `cases_mod.load_bench`, `cases_mod.load_cases`, `cases_mod.session_ops`, `gate_mod.state` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work; the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `counts`, `next_action`, `saved`, `suggest`, `trace_id`, `verdict` into the answer envelope |
| Empty answer | yes, and names where to go instead: `quality_suite`, `quality_cases` |

```mermaid
flowchart TD
  Start[query quality_trace]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[cases_mod.evaluate_one]
  Call1[cases_mod.gate_decisions]
  Call2[cases_mod.load_bench]
  Found{found}
  Empty[empty result + suggest: quality_suite quality_cases]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate -- open --> Rev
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

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `quality_trace`.

## Around this group

← this is the first operation of the group

→ next in the group: [`quality_suite`](op-quality_suite)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_quality_trace` in `src/ragraf/facade.py:9146` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_quality_trace`, `src/ragraf/facade.py:9146`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
