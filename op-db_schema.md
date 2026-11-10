# db_schema

Structure of the live databases: tables, columns, types, indexes.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_schema` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query db_schema …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str \| None` | `None` |
| `database` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

Result keys visible in the code: `info`, `tables`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_schema`.

## Around this group

← previous in the group: [`schema`](op-schema)

→ next in the group: [`db_table`](op-db_table)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_schema` in `src/ragraf/facade.py:1442` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
