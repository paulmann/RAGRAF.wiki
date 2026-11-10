# db_table

One table in detail: columns, indexes, relations, hidden fields.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_table` · read-only · idempotent · can reach outside the machine · requires `table` |
| **CLI** | `ragraf -p <config> query db_table …` |

## Why it exists

One table answered in full: columns, indexes, keys, relations and hidden fields. It is the detailed view that a schema listing cannot give, and the one a change to a single table starts from.

## What it solves

- See everything a single table carries before editing it.
- Read hidden fields that a listing does not show.
- Take the keys and relations the table participates in.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query db_table --table orders
```

The same call through MCP: `ragraf_db_table(table=…)`.

The call was made on the demo corpus and was refused: **refused: the live database layer has no such table**

A refusal is part of the contract: the operation names why it cannot answer instead of returning an empty result that would read like "nothing exists".


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str` | required |
| `database` | `str \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.table_detail` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | nothing outside its own answer |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query db_table]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.table_detail]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_table`.

## Around this group

← previous in the group: [`db_schema`](op-db_schema)

→ next in the group: [`db_relations`](op-db_relations)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_table` in `src/ragraf/facade.py:1465` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_db_table`, `docs/03_implementation/DB_INDEX.md:219`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
