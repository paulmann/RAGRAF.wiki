# write_check

Checking the write plan against the schema BEFORE execution (U1).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_write_check` · read-only · idempotent · requires `table` |
| **CLI** | `ragraf -p <config> query write_check …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str` | required |
| `columns` | `list[str] \| None` | `None` |
| `operation` | `str` | `'insert'` |
| `values` | `int \| None` | `None` |

## What it returns

Result keys visible in the code: `all_required_columns`, `checked_columns`, `column_count`, `columns_marks`, `default_expression_columns`, `generated_columns`, `generated_from_live`, `generated_from_migrations`, `generated_kinds`, `generated_requested`, `insert_required`, `keys_live`, `live_only_columns`, `note`, `operation`, `primary_key`, `source`, `table`, `table_found`, `unknown_columns`, `values_count`, `values_mismatch`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `write_check`.

## Around this group

← previous in the group: [`table_usage`](op-table_usage)

→ next in the group: [`policy_trace`](op-policy_trace)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_write_check` in `src/ragraf/facade.py:7186` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
