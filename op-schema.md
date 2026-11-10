# schema

Database schema from the project's migrations (M2, P1-4).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_schema` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query schema …` |

## Why it exists

A column's properties are returned as separate fields rather than as one `column_key` string, because decisions about writing are taken from them (`write_check`), and "a string every reader parses itself" had already produced a measured defect: a column was taken for a generated one because of the substring `GENERATED`.

## What it solves

- Read the schema the migrations describe, without a database connection.
- See column properties as fields that can be tested, not as text to be parsed again.
- Feed the write check with facts instead of with assumptions.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query schema
```

The same call through MCP: `ragraf_schema()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "schema",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": [
  {
   "table_id": "034660c6ef73c5d063141eea42c77d33972cbea6",
   "table_name": "users",
   "engine": "InnoDB",
   "source": "migration",
   "columns": [
    "... 1 more"
   ],
   "primary_key": [
    "user_id"
   ],
   "unique_columns": [],
   "generated_columns": []
  },
  {
   "table_id": "44cefd27bab87272b1ec740aab29641e64fcfb01",
   "table_name": "orders",
   "engine": "InnoDB",
   "source": "migration",
   "columns": [
    "... 2 more"
   ],
   "primary_key": [
    "order_id"
   ],
   "unique_columns": [],
   "generated_columns": []
  }
 ],
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `columns_total`, `generated_total`, `live_databases`, `live_table_names`, `live_tables`, `migrations_tables`, `schema_source`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `columns_total`, `generated_total`, `live_databases`, `live_table_names`, `live_tables`, `migrations_tables`, `schema_source`, `suggest` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query schema]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `schema`.

## Around this group

← this is the first operation of the group

→ next in the group: [`db_schema`](op-db_schema)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_schema` in `src/ragraf/facade.py:6619` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_schema`, `src/ragraf/facade.py:6619`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
