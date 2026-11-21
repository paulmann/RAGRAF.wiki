# contract_pin_sample

Behaviour probe: what an operation actually returns, hashed without the volatile fields — the part a signature pin cannot see.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `contract-pin` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_contract_pin_sample` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query contract_pin_sample …` |

## Why it exists

A pin sees the shape: the name, the parameters with their defaults, the keys of the answer. An edit that keeps the shape but changes the result is invisible to it, which was stated in section 6 of the document and checked by nothing. Here the answer is called and hashed without the volatile fields — revision, freshness, durations, session numbers.

## What it solves

- Catch a change of behaviour that keeps the signature intact.
- Take a sample, compare with a recorded one, or accept the current behaviour as the new one with a mandatory human name and a history row.
- Read the limits: only what can be called is sampled, the rest is `not_sampled` with a reason, and a behaviour difference is a warning rather than a refusal.

## How to use it

Command line: `ragraf -p <config> query contract_pin_sample`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query contract_pin_sample
```

The same call through MCP: `ragraf_contract_pin_sample()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `mode` | `str` | `'compare'` |
| `op` | `str` | `''` |
| `limit` | `int` | `50` |
| `by` | `str` | `''` |
| `note` | `str` | `''` |
| `only_changed` | `bool` | `False` |
| `except_ops` | `str` | `''` |

## What it returns

Result keys visible in the code: `mode`, `probes`, `scope`, `selected`, `state`.

The body also writes these fields into the answer envelope itself (`extra`): `changed`, `next_action`, `not_sampled`, `sampled`, `selected`, `state`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `pin_mod.accept`, `pin_mod.changed_ops`, `pin_mod.compare`, `pin_mod.ensure_schema`, `pin_mod.sample_state`, `pin_mod.take` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `changed`, `next_action`, `not_sampled`, `sampled`, `selected`, `state` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query contract_pin_sample]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[pin_mod.accept]
  Call1[pin_mod.changed_ops]
  Call2[pin_mod.compare]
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

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `contract_pin_sample`.

## Around this group

← previous in the group: [`contract_pin_history`](op-contract_pin_history)

→ next in the group: [`contract_drift`](op-contract_drift)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_contract_pin_sample` in `src/ragraf/facade.py:1788` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_contract_pin_sample`, `src/ragraf/facade.py:1788`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
