# license_offline

Offline licence for a closed contour: request, issue, acceptance, transfer.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `offline-license` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_license_offline` · may change state |
| **CLI** | `ragraf -p <config> query license_offline …` |

## Why it exists

Four kinds of work in one operation, because they are one contour and one reason for refusal: `request` names the installation and needs no signing key and no network; `issue` signs a licence for an installation from a request; `accept` takes a licence — signature and authorship first, then the fingerprint of the installation, then comparison with the request; `transfer` is a separate explicit step that requires a new signature. The edition refusal stands before all of this work, so on Community the answer is a reason about the edition, not "no key".

## What it solves

- Run a closed network without an online licence server.
- Produce and accept a licence in four explicit steps.
- Read a refusal as either an edition refusal or a missing key, never as an empty file.

## How to use it

Command line: `ragraf -p <config> query license_offline`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query license_offline
```

The same call through MCP: `ragraf_license_offline()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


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

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `edition_mod.license_path` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query license_offline]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[edition_mod.license_path]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `license_offline`.

## Around this group

← previous in the group: [`attest_bundle`](op-attest_bundle)

→ next in the group: [`contract_pin_status`](op-contract_pin_status)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_license_offline` in `src/ragraf/facade.py:8997` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_license_offline`, `src/ragraf/facade.py:8997`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
