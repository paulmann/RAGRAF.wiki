# contract_pin_status

Pinning of operation signatures: what is confirmed, what has diverged.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_pin_status` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query contract_pin_status …` |

## Why it exists

The surface of the product is described by data (`surface`), but nothing watched that a client calls the description it counted on: an edit of a parameter default or a vanished result key looked like "the index lies" rather than "the contract changed". Here the divergence and its age are visible.

## What it solves

- See which operation descriptions are confirmed and which have diverged.
- See the age of a divergence.
- Rely on the absence of self-confirmation: nothing is changed here, and confirming is a separate operation and a separate human decision.

## How to use it

Command line: `ragraf -p <config> query contract_pin_status`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query contract_pin_status
```

The same call through MCP: `ragraf_contract_pin_status()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `limit` | `int` | `50` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `breaks`, `mismatches`, `next_action`, `pin_age_seconds`, `pin_changed_age_seconds`, `pin_changed_at`, `pin_changes`, `pin_state`, `pinned`, `unpinned`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `pin_mod.ensure_schema`, `pin_mod.status`, `util.next_action` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `breaks`, `mismatches`, `next_action`, `pin_age_seconds`, `pin_changed_age_seconds`, `pin_changed_at`, `pin_changes`, `pin_state`, `pinned`, `unpinned` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query contract_pin_status]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[pin_mod.ensure_schema]
  Call1[pin_mod.status]
  Call2[util.next_action]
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

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_pin_status`.

## Around this group

← previous in the group: [`license_offline`](op-license_offline)

→ next in the group: [`contract_pin_approve`](op-contract_pin_approve)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_pin_status` in `src/ragraf/facade.py:2075` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_contract_pin_status`, `src/ragraf/facade.py:2075`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
