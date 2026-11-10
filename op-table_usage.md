# table_usage

Who reads a table and who writes it (U4, U5).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_table_usage` · read-only · idempotent · requires `table` |
| **CLI** | `ragraf -p <config> query table_usage …` |

## Why it exists

The answer to "where exactly is the insert" needs the access kind kept, not computed at extraction and thrown away: every fact carries `write` and `access` (select, insert, update, delete, ddl). Tables absent from the migration schema are listed apart in `unresolved_tables`, because the table-name pattern also fires on language constructs and markup, and phantom names used to be mixed in with confirmed tables.

## What it solves

- See who reads a table and who writes it, with the kind of access.
- Filter by direction: `all`, `read` or `write`.
- Tell a table confirmed by the schema from a name that merely looks like one.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query table_usage --table orders
```

The same call through MCP: `ragraf_table_usage(table=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "table_usage",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "table": "orders",
  "table_in_schema": true,
  "references": [
   {
    "path": "web/order2.php",
    "line": 5,
    "symbol": {},
    "kind": "queries",
    "provenance": "stated",
    "evidence": "web/order2.php:5",
    "write": false,
    "access": "select",
    "sql": "SELECT order_id FROM orders WHERE user_id =",
    "via": "literal"
   }
  ],
  "read_count": 1,
  "write_count": 0,
  "unresolved_tables": []
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str` | required |
| `limit` | `int` | `200` |
| `mode` | `str` | `'all'` |

## What it returns

Result keys visible in the code: `read_count`, `references`, `table`, `table_in_schema`, `unresolved_tables`, `write_count`.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `schema_source`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.loads` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `note`, `schema_source`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query table_usage]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.loads]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `table_usage`.

## Around this group

← previous in the group: [`db_cross`](op-db_cross)

→ next in the group: [`write_check`](op-write_check)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_table_usage` in `src/ragraf/facade.py:6732` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_table_usage`, `src/ragraf/facade.py:6732`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
