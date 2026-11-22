# stale_cascade

What to recompute after the inputs change: a cascade along fact → fact edges.

| | |
|---|---|
| **Group** | [Provenance and staleness](04-Operations-Reference#provenance-and-staleness) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `provenance` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_stale_cascade` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query stale_cascade …` |

## Why it exists

The difference from `dependents` is in the question, not in the walk: there it is "what depends on one fact", here it is "what has to be recomputed when this set changed", with marks and their closing. There are three kinds of call and one per call: `apply` writes marks, `clear` closes them after recomputation, and an empty `changed` reads what is already marked.

## What it solves

- Plan the recomputation that follows a change of inputs.
- Close the marks after recomputation, so the cascade is a loop and not a one-way alarm.
- Read the marks already in place without writing new ones.
- Trust the revision: a mark belongs to a revision and is not reported as the current state after reindexing.

## How to use it

Command line: `ragraf -p <config> query stale_cascade`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query stale_cascade
```

The same call through MCP: `ragraf_stale_cascade()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `changed` | `str` | `''` |
| `depth` | `int` | `3` |
| `apply` | `bool` | `False` |
| `clear` | `bool` | `False` |
| `limit` | `int` | `50` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `counts`, `next_action`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.next_action` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `counts`, `next_action`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `dependents`, `doc_asof` |

```mermaid
flowchart TD
  Start[query stale_cascade]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.next_action]
  Found{found}
  Empty[empty result + suggest: dependents doc_asof]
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

The boundary of the whole **Provenance and staleness** group is stated once, on the [reference page](04-Operations-Reference#provenance-and-staleness). It is a sentence about the group, so it is not repeated here as if it were a sentence about `stale_cascade`.

## Around this group

← previous in the group: [`dependents`](op-dependents)

→ this is the last operation of the group

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Provenance and staleness](04-Operations-Reference#provenance-and-staleness)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_stale_cascade` in `src/ragraf/facade.py:6669` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_stale_cascade`, `src/ragraf/facade.py:6669`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
