# dependents

What relied on a fact: direct and transitive dependencies along the edges.

| | |
|---|---|
| **Group** | [Provenance and staleness](04-Operations-Reference#provenance-and-staleness) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `provenance` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_dependents` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query dependents …` |

## Why it exists

A fact that other facts rest on cannot be changed alone. The input is the identifier of a fact or its address (`path:lines`), and the walk is breadth-first to `depth` (three by default). The split is mandatory and stated on every row: `derived` is recomputed automatically, `stated` is a human decision rather than a computation.

## What it solves

- See what rests on a fact before changing it.
- Know, per dependency, whether it is recomputed or decided by a person.
- See what lies beyond the depth cap: those facts are counted in `outside_cap`, because a silent cut would read as "nothing depends on it".

## How to use it

Command line: `ragraf -p <config> query dependents`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query dependents
```

The same call through MCP: `ragraf_dependents()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `fact` | `str` | `''` |
| `locator` | `str` | `''` |
| `depth` | `int` | `3` |
| `include_stated` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `counts`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `counts`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `doc_asof`, `doc_search` |

```mermaid
flowchart TD
  Start[query dependents]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: doc_asof doc_search]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Body
  Body --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Provenance and staleness** group is stated once, on the [reference page](04-Operations-Reference#provenance-and-staleness). It is a sentence about the group, so it is not repeated here as if it were a sentence about `dependents`.

## Around this group

← previous in the group: [`doc_asof`](op-doc_asof)

→ next in the group: [`stale_cascade`](op-stale_cascade)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Provenance and staleness](04-Operations-Reference#provenance-and-staleness)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_dependents` in `src/ragraf/facade.py:6208` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_dependents`, `src/ragraf/facade.py:6208`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
