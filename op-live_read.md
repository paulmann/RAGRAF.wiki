# live_read

Reading the current file, highlighting what differs from the index (FT-31).

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_live_read` · read-only · idempotent · can reach outside the machine · requires `path` |
| **CLI** | `ragraf -p <config> query live_read …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `path` | `str` | required |
| `start` | `int \| None` | `None` |
| `end` | `int \| None` | `None` |

## What it returns

Result keys visible in the code: `changed_since_index`, `path`, `requested`, `sha256_index`, `sha256_now`, `text`, `total_lines`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `live_read`.

## Around this group

← previous in the group: [`code`](op-code)

→ next in the group: [`neighbors`](op-neighbors)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_live_read` in `src/ragraf/facade.py:6223` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
