# db_drift

What changed: between revisions AND between migrations and the database (P1-4).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_drift` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query db_drift …` |

## Why it exists

Two different questions are answered together, and neither replaces the other: `drift` is what changed in the LIVE database between two index revisions, and `migrations_vs_live` is which tables and columns the migrations describe but the live database does not have, and the other way round. The second question was asked by nobody before this change: `db_drift` compared two revisions, `db_cross` compared the live database with table names from the code, and "migrations against the database" was checked by nothing.

## What it solves

- See what changed in the live database between two revisions.
- Find a migration that was never applied, and a table that exists without one.
- Keep the two questions apart instead of reading one as the other.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query db_drift
```

The same call through MCP: `ragraf_db_drift()`.

The call was made on the demo corpus and was refused: **refused: the live database layer was not collected for this revision, so there is nothing to compare**

A refusal is part of the contract: the operation names why it cannot answer instead of returning an empty result that would read like "nothing exists".


## Parameters

| Name | Type | Default |
|---|---|---|
| `previous_rev` | `str \| None` | `None` |

## What it returns

Result keys visible in the code: `drift`, `from`, `migrations_vs_live`, `to`.

The body also writes these fields into the answer envelope itself (`extra`): `live_only`, `migrations_only`, `note`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.drift`, `db_ops.migrations_vs_live` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `live_only`, `migrations_only`, `note` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query db_drift]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.drift]
  Call1[db_ops.migrations_vs_live]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_drift`.

## Around this group

← previous in the group: [`db_sample`](op-db_sample)

→ next in the group: [`db_cross`](op-db_cross)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_drift` in `src/ragraf/facade.py:1596` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_db_drift`, `src/ragraf/facade.py:1596`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
