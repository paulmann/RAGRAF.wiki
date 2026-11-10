# policy_trace

Tracing decisions about permissions (U6).

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_policy_trace` · read-only · idempotent · requires `symbol` |
| **CLI** | `ragraf -p <config> query policy_trace …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `symbol` | `str` | required |
| `action` | `str \| None` | `None` |
| `depth` | `int` | `3` |
| `limit` | `int` | `300` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

Result keys visible in the code: `action_filter`, `allows`, `body_read`, `callers`, `default_behavior`, `denies`, `lines`, `path`, `symbol`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `policy_trace`.

## Around this group

← previous in the group: [`write_check`](op-write_check)

→ next in the group: [`class_usage`](op-class_usage)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_policy_trace` in `src/ragraf/facade.py:6635` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
