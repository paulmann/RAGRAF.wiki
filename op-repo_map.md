# repo_map

Repository map: modules → files → key symbols, within a token budget.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_repo_map` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query repo_map …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `scope` | `str \| None` | `None` |
| `budget_tokens` | `int` | `2000` |
| `detail` | `str` | `'normal'` |

## What it returns

Result keys visible in the code: `budget_chars`, `budget_note`, `budget_tokens`, `chars_used`, `files`, `files_included`, `files_total`, `ranking`, `ranking_note`, `scope`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `repo_map`.

## Around this group

← previous in the group: [`freshness`](op-freshness)

→ next in the group: [`catalog`](op-catalog)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_repo_map` in `src/ragraf/facade.py:4257` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
