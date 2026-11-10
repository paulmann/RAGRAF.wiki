# contract_diff

Changes to the contract between two releases: what appeared, what disappeared and what changed, with breaking and compatible kept apart.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_diff` · read-only · idempotent · requires `before`, `after` |
| **CLI** | `ragraf -p <config> query contract_diff …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `before` | `str` | `''` |
| `after` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_diff`.

It confirms nothing: the decision stays with a human, and `contract_pin_approve` is what puts the pin.

## Around this group

← previous in the group: [`contract_drift`](op-contract_drift)

→ next in the group: [`contract_pin_history`](op-contract_pin_history)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_diff` in `src/ragraf/facade.py:2123` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. The one-line purpose and the note above are a translation of that signature's docstring, because the reference page does not carry this operation yet; everything else is read from the code.*
