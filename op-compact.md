# compact

Retention policy: how much `.ragraf` takes up and what can be removed.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_compact` · changes state · idempotent |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Why it exists

The operation that changes the disk must first name the numbers, so the default is a plan only and the decision stays with the caller. `apply=True` removes the tail of the rotation, CPG artefacts outside the storage and temporary files, then runs `VACUUM` where that is justified. The measurement that produced the operation (30.10.2026): `.ragraf` occupied 26 829 MB against 8 808 MB of index data, `cpg/` held artefacts of 473 revisions no longer in any store, and the lexical store held 7 729 196 rows of document layer from 265 revisions outside the history.

## What it solves

- See how much `.ragraf` occupies and what can be removed, before anything is removed.
- Reclaim space with a copy-first, count-first procedure instead of deleting blindly.
- Rely on the guards: the revision history in `control.sqlite` never changes, the active revision is protected by a check, artefacts with unrecognised names are left alone, and a deletion that touches the live revision rolls back with `StoragePolicyError`.

## How to use it

The operation has no `query` name in this build. [05 · CLI Reference](05-CLI-Reference) names the channels that do reach it: its MCP tool, and the subcommand of its layer.

The same call through MCP: `ragraf_compact()`.

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `apply` | `bool` | `False` |
| `vacuum` | `bool \| None` | `None` |
| `retain` | `int \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `next`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `storage_mod.apply`, `storage_mod.plan` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `next`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `index_status`, `compact` |

```mermaid
flowchart TD
  Start[query compact]
  Call0[storage_mod.apply]
  Call1[storage_mod.plan]
  Found{found}
  Empty[empty result + suggest: index_status compact]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Call1
  Call1 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `compact`.

**But one sentence of it is about this operation**, and it applies to every call of `compact`:

> Service operations change the state of the store, not the knowledge about the code: `compact` does not make the index fresher.

## Around this group

← previous in the group: [`index_status`](op-index_status)

→ next in the group: [`note`](op-note)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_compact` in `src/ragraf/facade.py:3401` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_compact`, `src/ragraf/facade.py:3401`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
