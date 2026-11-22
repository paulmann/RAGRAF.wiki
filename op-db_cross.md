# db_cross

"Code ↔ database" reconciliation: what does not match and who does what.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_cross` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query db_cross …` |

## Why it exists

Table names taken from the code arrive with proofs: `@table:` edges are a fact of language parsing (name, access kind, `path:line`), while a textual SQL sample is a heuristic for corpora without edges. Mixing them silently is not allowed, so every name carries its source.

## What it solves

- Find tables the code uses but the schema does not know, and the reverse.
- See who does what with a table: reads, writes, DDL.
- Read the blind spot separately: places where the table name is assembled at run time (`FROM $table`, `FROM " . $t . "`), without which "the table is not used in the code" would read as "it can be dropped".

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query db_cross
```

The same call through MCP: `ragraf_db_cross()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "db_cross",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "used_missing": [],
  "unused": [],
  "checked": 0,
  "checked_live": 0,
  "checked_migrations": 0,
  "plausible": false,
  "dynamic_sql": [
   {
    "path": "web/order.php",
    "line": 18,
    "kind": "FROM",
    "fragment": "$sql = \"SELECT order_id, units FROM {$table} WHERE user_id = \" . $userId;"
   },
   {
    "path": "src/app/repository.py",
    "line": 28,
    "kind": "FROM",
    "fragment": "rows = conn.execute(f\"SELECT order_id FROM {ORDERS_TABLE} WHERE user_id = ?\", (user_id,)).fetchall()"
   },
   "... 3 more"
  ],
  "code_names": 1
 },
 "limits_count": 2
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

This operation takes no parameters.

## What it returns

Result keys visible in the code: `code_names`, `dynamic_sql`.

The body also writes these fields into the answer envelope itself (`extra`): `used_sources`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.cross_check` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `used_sources` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query db_cross]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.cross_check]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_cross`.

## Around this group

← previous in the group: [`db_drift`](op-db_drift)

→ next in the group: [`table_usage`](op-table_usage)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_cross` in `src/ragraf/facade.py:2193` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_db_cross`, `src/ragraf/facade.py:2193`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
