# task_set

Naming the current task (`RAGRAF_TASK` without a client).

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | `ragraf -p <config> query task_set …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `name` | `str \| None` | `None` |
| `clear` | `bool` | `False` |

## What it returns

Result keys visible in the code: `changed`, `cleared`, `env_var`, `previous`, `root`, `state_file`, `task`, `ttl_seconds`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `task_set`.

## Around this group

← previous in the group: [`notes`](op-notes)

→ next in the group: [`task_stats`](op-task_stats)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_task_set` in `src/ragraf/facade.py:5498` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
