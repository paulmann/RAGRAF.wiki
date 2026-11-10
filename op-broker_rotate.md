# broker_rotate

Scheduled rotation of the value: `status` | `plan` | `run`.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `secret-broker` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_broker_rotate` · changes state |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Why it exists

A value scheduled for change needs a state, a plan and an execution, and they are different jobs: `status` says what is scheduled, what is overdue and how many leases are active, without writing anything; `plan` sets the date for a record; `run` changes the value now. In `run` the order is stated: the value changes first, then every lease of the record is revoked — the reverse order would leave a window where the lease is revoked and the value is still the old one.

## What it solves

- See what is due for rotation and what is already overdue.
- Schedule a rotation date for a record you own.
- Rotate now and have every lease of the record revoked.
- Rely on the safe gap: a lease remembers the version and answers `lease_stale` instead of handing out a new value under an old permission.

## How to use it

The operation has no `query` name in this build. [05 · CLI Reference](05-CLI-Reference) names the channels that do reach it: its MCP tool, and the subcommand of its layer.

The same call through MCP: `ragraf_broker_rotate()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `secret` | `str` | `''` |
| `mode` | `str` | `'status'` |
| `every_days` | `int` | `0` |
| `value` | `str` | `''` |
| `reason` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `mode`, `overdue`, `planned`, `revoked_leases`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `broker_mod.rotate` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `mode`, `overdue`, `planned`, `revoked_leases` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query broker_rotate]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[broker_mod.rotate]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `broker_rotate`.

## Around this group

← previous in the group: [`broker_issue`](op-broker_issue)

→ next in the group: [`sso_login`](op-sso_login)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_broker_rotate` in `src/ragraf/facade.py:9327` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_broker_rotate`, `src/ragraf/facade.py:9327`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
