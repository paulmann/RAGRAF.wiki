# db_schema

Structure of the live databases: tables, columns, types, indexes.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_schema` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query db_schema …` |

## Why it exists

The source here is the live database, not the migrations. A disagreement with `schema` — which reads migrations — is itself a finding: it shows that the migrations and the database have parted.

## What it solves

- Read the structure of a live database: tables, columns, types, indexes.
- Compare the live structure with what the migrations claim.
- Find the tables that exist in one and not in the other.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query db_schema
```

The same call through MCP: `ragraf_db_schema()`.

The call was made on the demo corpus and was refused: **refused: the live database layer was not collected for this revision, so there is no schema to show**

A refusal is part of the contract: the operation names why it cannot answer instead of returning an empty result that would read like "nothing exists".


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str \| None` | `None` |
| `database` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

Result keys visible in the code: `info`, `tables`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.schema`, `db_ops.summary` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | nothing outside its own answer |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query db_schema]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.schema]
  Call1[db_ops.summary]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_schema`.

## Around this group

← previous in the group: [`schema`](op-schema)

→ next in the group: [`db_table`](op-db_table)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_schema` in `src/ragraf/facade.py:1442` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_db_schema`, `src/ragraf/facade.py:1442`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
