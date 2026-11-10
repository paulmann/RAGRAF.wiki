# excludes

Profile of "noisy" directories: what is excluded and what that costs.

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `exclude-management` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_excludes` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query excludes …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `action` | `str` | `'show'` |
| `dirs` | `str` | `''` |
| `force` | `bool` | `False` |

## What it returns

Result keys visible in the code: `current`, `dirs`, `forced`, `impact`, `written`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `excludes`.

## Around this group

← previous in the group: [`dead_code`](op-dead_code)

→ next in the group: [`preflight`](op-preflight)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_excludes` in `src/ragraf/facade.py:5355` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
