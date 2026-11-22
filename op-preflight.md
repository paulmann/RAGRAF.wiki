# preflight

Price and boundaries BEFORE indexing: what it will cost and what will not be covered.

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `preflight` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_preflight` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query preflight …` |

## Why it exists

Indexing time used to be learned after the fact, and the blind spots — dynamic calls like `$obj->$method()` and `getattr` — were learned from wrong answers after the build. Here the answer is given before anything is created, and the operation creates NOTHING: no `.ragraf`, no directory, no file. That is checked as a property of the set, not promised in prose.

## What it solves

- Know the cost of indexing before paying it.
- Know what will not be covered, with dynamic spots named.
- Read `timing.available`: "time not estimated" and "time is zero" are different states, and merging them would promise an instant build where no parser is available.

## How to use it

Command line: `ragraf -p <config> query preflight`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query preflight
```

The same call through MCP: `ragraf_preflight()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `root` | `str` | `''` |
| `sample` | `int` | `50` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `code_files`, `dynamic_spots`, `estimated_total_ms`, `files`, `generated_share_promille`, `next_action`, `suggest`, `timing_available`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `preflight_mod.scan`, `util.next_action`, `util.to_posix` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `code_files`, `dynamic_spots`, `estimated_total_ms`, `files`, `generated_share_promille`, `next_action`, `suggest`, `timing_available` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query preflight]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[preflight_mod.scan]
  Call1[util.next_action]
  Call2[util.to_posix]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `preflight`.

## Around this group

← previous in the group: [`excludes`](op-excludes)

→ next in the group: [`drift_report`](op-drift_report)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_preflight` in `src/ragraf/facade.py:1761` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_preflight`, `src/ragraf/facade.py:1761`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
