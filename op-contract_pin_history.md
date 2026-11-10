# contract_pin_history

History of the pinned set: who changed it, when, and from which hash to which, with a summary by author and by object.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_pin_history` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query contract_pin_history …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `kind` | `str` | `''` |
| `op` | `str` | `''` |
| `limit` | `int` | `50` |

## What it returns

Result keys visible in the code: `changes`, `filter`, `retention`, `summary`, `total`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_pin_history`.

## Around this group

← previous in the group: [`contract_diff`](op-contract_diff)

→ next in the group: [`contract_pin_sample`](op-contract_pin_sample)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_pin_history` in `src/ragraf/facade.py:1946` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. The one-line purpose and the note above are a translation of that signature's docstring, because the reference page does not carry this operation yet; everything else is read from the code.*
