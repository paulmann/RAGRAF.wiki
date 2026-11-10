# contract_diff

Changes to the contract between two releases: what appeared, what disappeared and what changed, with breaking and compatible kept apart.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_diff` · read-only · idempotent · requires `before`, `after` |
| **CLI** | `ragraf -p <config> query contract_diff …` |

## Why it exists

Two files `ops_pins.json`, before and after, give a report of what appeared, what disappeared and what changed, with breaking and compatible kept apart. Nowhere does it confirm anything: the decision stays with a person, and the pin is set by `contract_pin_approve`.

## What it solves

- Summarise the change of the contract between two releases.
- Separate breaking changes from compatible ones.
- Read the report without it silently approving what it describes.

## How to use it

Command line: `ragraf -p <config> query contract_diff`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query contract_diff
```

The same call through MCP: `ragraf_contract_diff(before=…, after=…)`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `before` | `str` | `''` |
| `after` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `breaking`, `compatible`, `next_action`, `verdict`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `diff_mod.diff`, `util.next_action` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `breaking`, `compatible`, `next_action`, `verdict` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query contract_diff]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[diff_mod.diff]
  Call1[util.next_action]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_diff`.

## Around this group

← previous in the group: [`contract_drift`](op-contract_drift)

→ next in the group: [`contract_pin_history`](op-contract_pin_history)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_diff` in `src/ragraf/facade.py:2123` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_contract_diff`, `src/ragraf/facade.py:2123`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
