# task_stats

Report line for a task: what the work was evidenced by.

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_task_stats` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query task_stats …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `task` | `str \| None` | `None` |
| `fmt` | `str` | `'markdown'` |
| `limit` | `int` | `10` |

## What it returns

Result keys visible in the code: `figures`, `markdown`, `report`, `task`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `task_stats`.

## Around this group

← previous in the group: [`task_set`](op-task_set)

→ this is the last operation of the group

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_task_stats` in `src/ragraf/facade.py:5317` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
