# attest_bundle

Attesting a delivery: assemble a signed bundle or verify a ready one.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `attestation` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_attest_bundle` · may change state |
| **CLI** | `ragraf -p <config> query attest_bundle …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `verify` | `bool` | `False` |
| `out` | `str` | `''` |
| `bundle` | `str` | `''` |
| `tree` | `str` | `''` |
| `with_sbom` | `bool` | `False` |
| `with_editions` | `bool` | `True` |
| `gate_report` | `str` | `''` |
| `sign` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `attest_bundle`.

## Around this group

← previous in the group: [`siem_test`](op-siem_test)

→ next in the group: [`license_offline`](op-license_offline)

[The full table with all 77 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_attest_bundle` in `src/ragraf/facade.py:8421` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
