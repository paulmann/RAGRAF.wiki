# drift_ack

Acknowledging deltas: appending an ack, WITHOUT deleting the entry (FT-36).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_drift_ack` · may change state · idempotent · requires `entry_ids` |
| **CLI** | `ragraf -p <config> query drift_ack …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `entry_ids` | `list[int]` | required |
| `note` | `str \| None` | `None` |
| `by_whom` | `str` | `'agent'` |

## What it returns

Result keys visible in the code: `acked`, `requested`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `drift_ack`.

## Around this group

← previous in the group: [`drift_report`](op-drift_report)

→ this is the last operation of the group

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_drift_ack` in `src/ragraf/facade.py:7744` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
