# write_check

Checking the write plan against the schema BEFORE execution (U1).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_write_check` · read-only · idempotent · requires `table` |
| **CLI** | `ragraf -p <config> query write_check …` |

## Why it exists

Defect number 7 on the range: the code wrote into columns `AuthorUserID` and `UpdatedBy` that the journal tables do not have (they have `InitiatorID`, and `UpdatedBy` exists in one table only). The driver error 42S22 surfaced at the first save — that is, after the code was written and run. The schema was in the index, but no operation answered "check my column list", so it was done by eye every time.

## What it solves

- Check a planned INSERT or UPDATE against the schema before running it.
- See unknown columns with the nearest similar name, so a typo is fixed by one comparison.
- Learn which NOT NULL columns without a default must be given.
- Keep working without a database: the source is the schema from migrations, and no connection is opened.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query write_check --table orders --columns user_id,units
```

The same call through MCP: `ragraf_write_check(table=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "write_check",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "table": "orders",
  "table_found": true,
  "operation": "insert",
  "checked_columns": [
   "user_id",
   "units"
  ],
  "unknown_columns": [],
  "insert_required": [],
  "all_required_columns": [
   "user_id"
  ],
  "primary_key": [
   "order_id"
  ],
  "column_count": 4,
  "source": "migration",
  "generated_columns": [],
  "generated_kinds": {},
  "generated_from_migrations": [],
  "generated_from_live": [],
  "generated_requested": [],
  "live_only_columns": [],
  "keys_live": {
   "primary": [],
   "unique": []
  },
  "default_expression_columns": [],
  "columns_marks": {
   "order_id": {
    "pk": true,
    "unique": false,
    "auto_increment": false,
    "generated": false,
    "generated_kind": "",
    "has_default": false,
    "nullable": true
   },
   "user_id": {
    "pk": false,
    "unique": false,
    "auto_increment": false,
    "generated": false,
    "generated_kind": "",
    "has_default": false,
    "nullable": false
   },
   "units": {
    "pk": false,
    "unique": false,
    "auto_increment": false,
    "generated": false,
    "generated_kind": "",
    "has_default": true,
    "nullable": false
   },
   "created_at": {
    "pk": false,
    "unique": false,
    "auto_increment": false,
    "generated": false,
    "generated_kind": "",
    "has_default": false,
    "nullable": true
   }
  },
  "values_mismatch": false,
  "problems": []
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str` | required |
| `columns` | `list[str] \| None` | `None` |
| `operation` | `str` | `'insert'` |
| `values` | `int \| None` | `None` |

## What it returns

Result keys visible in the code: `all_required_columns`, `checked_columns`, `column_count`, `columns_marks`, `default_expression_columns`, `generated_columns`, `generated_from_live`, `generated_from_migrations`, `generated_kinds`, `generated_requested`, `insert_required`, `keys_live`, `live_only_columns`, `note`, `operation`, `primary_key`, `source`, `table`, `table_found`, `unknown_columns`, `values_count`, `values_mismatch`.

The body also writes these fields into the answer envelope itself (`extra`): `problem`, `problems`, `similar_tables`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.schema`, `util.closest_names` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `problem`, `problems`, `similar_tables`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `schema`, `db_schema` |

```mermaid
flowchart TD
  Start[query write_check]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.schema]
  Call1[util.closest_names]
  Found{found}
  Empty[empty result + suggest: schema db_schema]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `write_check`.

## Around this group

← previous in the group: [`table_usage`](op-table_usage)

→ next in the group: [`policy_trace`](op-policy_trace)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_write_check` in `src/ragraf/facade.py:7566` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_write_check`, `src/ragraf/facade.py:7566`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
