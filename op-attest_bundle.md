# attest_bundle

Attesting a delivery: assemble a signed bundle or verify a ready one.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `attestation` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_attest_bundle` · may change state |
| **CLI** | `ragraf -p <config> query attest_bundle …` |

## Why it exists

Building a set and checking it are one operation with the `verify` switch, because both answer one question: can this be handed to an auditor. Building a set without being able to verify it would mean issuing evidence without a means of checking it. Verification recomputes the hashes FROM THE FILES: the manifest is signed, so replacing a byte in any document of the set is caught by comparing the content with the signed hash. A set without a signature is marked `signed=false` and is never called verified.

## What it solves

- Collect a signed attestation set for delivery.
- Verify a set by recomputing hashes from the files.
- See an unsigned set for what it is.

## How to use it

Command line: `ragraf -p <config> query attest_bundle`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query attest_bundle
```

The same call through MCP: `ragraf_attest_bundle()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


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

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `attest_mod.AttestRefusal`, `attest_mod.collect`, `attest_mod.verify` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query attest_bundle]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[attest_mod.AttestRefusal]
  Call1[attest_mod.collect]
  Call2[attest_mod.verify]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `attest_bundle`.

## Around this group

← previous in the group: [`siem_test`](op-siem_test)

→ next in the group: [`license_offline`](op-license_offline)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_attest_bundle` in `src/ragraf/facade.py:8958` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_attest_bundle`, `src/ragraf/facade.py:8958`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
