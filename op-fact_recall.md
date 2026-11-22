# fact_recall

Reading facts by substring, namespace or tags; expired ones only on an explicit request.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `memory-facts` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_fact_recall` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query fact_recall …` |

## Why it exists

Reading facts had to answer what a fact memory is for: «what do we already know about this» without reading everything. Expired facts are not deleted, so ordinary reading hides them and names how many were hidden — otherwise «the fact disappeared» would look like «the fact was erased».

## What it solves

- Find facts by a substring, a namespace or tags; the freshest come first.
- Ask for expired facts explicitly with `include_expired` instead of guessing why one is missing.
- Read `expired_hidden` as the count of facts that exist but are past their term.

## How to use it

Command line: `ragraf -p <config> query fact_recall`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query fact_recall
```

The same call through MCP: `ragraf_fact_recall()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one; the form is exact, the answer is not shown.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | `''` |
| `namespace` | `str` | `''` |
| `tags` | `str` | `''` |
| `include_expired` | `bool` | `False` |
| `limit` | `int` | `50` |
| `now` | `float \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `expired_hidden`, `now`, `source`, `suggest`, `total`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `facts_mod.FactStore` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `expired_hidden`, `now`, `source`, `suggest`, `total` into the answer envelope |
| Empty answer | yes, and names where to go instead: `fact_store` |

```mermaid
flowchart TD
  Start[query fact_recall]
  Call0[facts_mod.FactStore]
  Found{found}
  Empty[empty result + suggest: fact_store]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `fact_recall`.

## Around this group

← previous in the group: [`fact_store`](op-fact_store)

→ next in the group: [`fact_replace`](op-fact_replace)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_fact_recall` in `src/ragraf/facade.py:5540` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_fact_recall`, `src/ragraf/facade.py:5540`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
