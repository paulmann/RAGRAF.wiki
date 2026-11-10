# contract_drift

Reconciling intent and code by FQN: modules, dependencies, contracts.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-drift` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_drift` · read-only · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query contract_drift …` |

## Why it exists

Intent lives OUTSIDE the code, in an external YAML manifest of the project, and here it is compared with the computed graph. The operation only reads: the manifest is written by the project, and RAGRAF neither creates nor edits it. The split was measured: intent smeared across comments inside the code can neither be checked nor required, while a manifest can.

## What it solves

- Compare the declared modules, dependencies and contracts with the computed graph by FQN.
- Check anchors in comments as a second input (`source=anchors` or `both`), subordinate to the manifest: a disagreement is the finding `anchor_conflict` with two addresses.
- Read `binds` to see how many contracts are bound to nodes — `resolved` (full fqn, a fact), `derived` (file plus name, a conclusion), `unresolved` (a refusal).
- Treat a missing manifest as a normal state: `found=false` with the reason `no manifest` and exit code 0, not a call error.

## How to use it

Command line: `ragraf -p <config> query contract_drift`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query contract_drift
```

The same call through MCP: `ragraf_contract_drift()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `manifest_path` | `str \| None` | `None` |
| `source` | `str` | `'manifest'` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `anchors`, `binds`, `declared`, `drift_total`, `manifest`, `note`, `reason`, `source`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `anchors_mod.load`, `contracts_mod.analyze`, `contracts_mod.default_manifest_path`, `contracts_mod.load_manifest`, `util.to_posix` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work; the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `anchors`, `binds`, `declared`, `drift_total`, `manifest`, `note`, `reason`, `source`, `suggest` into the answer envelope |
| Empty answer | yes, and names a next step in words (written in Russian in this build) |

```mermaid
flowchart TD
  Start[query contract_drift]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[anchors_mod.load]
  Call1[contracts_mod.analyze]
  Call2[contracts_mod.default_manifest_path]
  Found{found}
  Empty[empty result + a named next step]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate -- open --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_drift`.

## Around this group

← previous in the group: [`contract_pin_approve`](op-contract_pin_approve)

→ next in the group: [`contract_diff`](op-contract_diff)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_drift` in `src/ragraf/facade.py:1612` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_contract_drift`, `src/ragraf/facade.py:1612`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
