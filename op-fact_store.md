# fact_store

Storing a fact with a key, a version and a lifetime; a second live record for the same key is refused with the current version.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `memory-facts` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_fact_store` · may change state · requires `subject`, `predicate`, `value` |
| **CLI** | `ragraf -p <config> query fact_store …` |

## Why it exists

Knowledge such as «part of the columns in this database are generated, writes are refused» is rediscovered by every session, and a fact recorded twice in two different ways is not distinguishable from two facts. The key `namespace`+`subject`+`predicate` is taken once: a second record is refused with `fact_exists` and the version currently in force, and a change goes through `fact_replace` where the reason is asked for.

## What it solves

- Record a short piece of knowledge with an address, so it is found by key rather than by reading everything.
- Keep a lifetime on purpose: `ttl_days=0` means «no term», and an expired fact is hidden from ordinary reads, not deleted.
- Treat the answer as agent knowledge, not as an index fact: `source` is `fact`, and `secret_scan` says whether the value was checked against the vault.
- Read a refusal `fact_exists` as «this key is taken», never as a storage failure.

## How to use it

Command line: `ragraf -p <config> query fact_store`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query fact_store
```

The same call through MCP: `ragraf_fact_store(subject=…, predicate=…, value=…)`.

**No executed example.** This operation writes state (a fact record), so the demo run does not call it: an example would have had to change the corpus to exist.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `subject` | `str` | `''` |
| `predicate` | `str` | `''` |
| `value` | `str` | `''` |
| `namespace` | `str` | `'default'` |
| `confidence` | `float` | `1.0` |
| `ttl_days` | `int` | `0` |
| `tags` | `str` | `''` |
| `path` | `str` | `''` |
| `task` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `source`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `facts_mod.FactStore` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `note`, `source` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query fact_store]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[facts_mod.FactStore]
  Found{found}
  Empty[empty result]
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

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `fact_store`.

## Around this group

← previous in the group: [`task_stats`](op-task_stats)

→ next in the group: [`fact_recall`](op-fact_recall)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_fact_store` in `src/ragraf/facade.py:5393` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_fact_store`, `src/ragraf/facade.py:5393`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
