# contract_pin_history

History of the pinned set: who changed it, when, and from which hash to which, with a summary by author and by object.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_pin_history` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query contract_pin_history …` |

## Why it exists

`contract_pin_status` names the LAST change, but not how often the contract was broken this month or by whom: a pin keeps one row per object. Here every change is a row, and a summary by author and by object sits above them. The answer says itself that it is a counter and not an assessment, since one change can be a large edit and another a version bump.

## What it solves

- See who changed the pinned set, when, and from which hash to which.
- Get a summary by author and by object.
- Rely on the fact that nothing is changed here: cleaning the history is part of the confirmation.

## How to use it

Command line: `ragraf -p <config> query contract_pin_history`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query contract_pin_history
```

The same call through MCP: `ragraf_contract_pin_history()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `kind` | `str` | `''` |
| `op` | `str` | `''` |
| `limit` | `int` | `50` |

## What it returns

Result keys visible in the code: `changes`, `filter`, `retention`, `summary`, `total`.

The body also writes these fields into the answer envelope itself (`extra`): `changes`, `changes_total`, `latest`, `latest_citation`, `next_action`, `retention`, `top_author`, `top_object`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `pin_mod.authors`, `pin_mod.ensure_schema`, `pin_mod.history`, `util.next_action` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `changes`, `changes_total`, `latest`, `latest_citation`, `next_action`, `retention`, `top_author`, `top_object` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query contract_pin_history]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[pin_mod.authors]
  Call1[pin_mod.ensure_schema]
  Call2[pin_mod.history]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_pin_history`.

## Around this group

← previous in the group: [`contract_pin_approve`](op-contract_pin_approve)

→ next in the group: [`contract_pin_sample`](op-contract_pin_sample)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_pin_history` in `src/ragraf/facade.py:1946` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_contract_pin_history`, `src/ragraf/facade.py:1946`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
