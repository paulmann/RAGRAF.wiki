# license_offline

Offline licence for a closed contour: request, issue, acceptance, transfer.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `offline-license` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_license_offline` · may change state |
| **CLI** | `ragraf -p <config> query license_offline …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `mode` | `str` | `'accept'` |
| `request` | `str` | `''` |
| `license` | `str` | `''` |
| `out` | `str` | `''` |
| `edition_name` | `str` | `''` |
| `licensee` | `str` | `''` |
| `days` | `int` | `365` |
| `note` | `str` | `''` |
| `public_key` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `license_offline`.

## Around this group

← previous in the group: [`attest_bundle`](op-attest_bundle)

→ next in the group: [`contract_pin_status`](op-contract_pin_status)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_license_offline` in `src/ragraf/facade.py:8585` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
