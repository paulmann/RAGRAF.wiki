# fact_forget

Forgetting a fact: a tombstone and a reason in the notes journal, the record itself is not deleted.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `memory-facts` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_fact_forget` · changes state · requires `fact_id` |
| **CLI** | `ragraf -p <config> query fact_forget …` |

## Why it exists

A fact that is no longer true must stop being read without disappearing from the record: the full history is the only way to explain afterwards why the fact changed. Forgetting is therefore soft — a tombstone, the history and the reason kept in the notes journal.

## What it solves

- Retire a fact that stopped being true, with a reason.
- Rely on the row staying in place: `is_deleted=1`, history intact, the reason in the notes journal (`task="fact_forget"`).
- Read `note_error` when the journal write failed: the forgetting stands, and the field says the reason was not recorded.

## How to use it

Command line: `ragraf -p <config> query fact_forget`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query fact_forget
```

The same call through MCP: `ragraf_fact_forget(fact_id=…)`.

**No executed example.** This operation writes state (a fact record), so the demo run does not call it: an example would have had to change the corpus to exist.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `fact_id` | `str` | `''` |
| `reason` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `source`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `facts_mod.FactStore` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `source` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query fact_forget]
  Call0[facts_mod.FactStore]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `fact_forget`.

## Around this group

← previous in the group: [`fact_replace`](op-fact_replace)

→ next in the group: [`fact_history`](op-fact_history)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_fact_forget` in `src/ragraf/facade.py:5602` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_fact_forget`, `src/ragraf/facade.py:5602`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
