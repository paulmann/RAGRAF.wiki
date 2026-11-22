# broker_issue

Issuing a secret on request: a lease with a term, a grantor and a reason.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `secret-broker` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_broker_issue` · may change state · requires `secret` |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Why it exists

A secret handed out has to be tied to a reason and a term, otherwise the vault turns into a list of values. One kind of lease covers two cases: for yourself it needs a valid access to the vault and the value is returned at once when `reveal` is true; for another agent it needs the status of a disposer (author of the record or administrator) and the value is not returned at all — the named agent receives it with its own call.

## What it solves

- Take a secret for one task, with a term and a reason.
- Grant a lease to another agent without sending the value through your own context.
- Rely on a single redemption: a second call on a used lease returns `lease_used`, a changed value gives `lease_stale`, an expired term gives `lease_expired`.
- Read `ttl_minutes=0` as "as configured" (`broker_default_ttl_minutes`), never as "indefinite": the ceiling is `broker_max_ttl_minutes`.

## How to use it

The operation has no `query` name in this build. [05 · CLI Reference](05-CLI-Reference) names the channels that do reach it: its MCP tool, and the subcommand of its layer.

The same call through MCP: `ragraf_broker_issue(secret=…)`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `secret` | `str` | `''` |
| `agent` | `str` | `''` |
| `ttl_minutes` | `int` | `0` |
| `reason` | `str` | `''` |
| `reveal` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `lease_id`, `lease_state`, `redeemed`, `value_revealed`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `broker_mod.issue` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `lease_id`, `lease_state`, `redeemed`, `value_revealed` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query broker_issue]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[broker_mod.issue]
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

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `broker_issue`.

## Around this group

← previous in the group: [`shared_index_query`](op-shared_index_query)

→ next in the group: [`broker_rotate`](op-broker_rotate)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_broker_issue` in `src/ragraf/facade.py:9681` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_broker_issue`, `src/ragraf/facade.py:9681`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
