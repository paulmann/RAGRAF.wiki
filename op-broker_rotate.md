# broker_rotate

Scheduled rotation of the value: `status` | `plan` | `run`.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `secret-broker` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_broker_rotate` · changes state |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Parameters

| Name | Type | Default |
|---|---|---|
| `secret` | `str` | `''` |
| `mode` | `str` | `'status'` |
| `every_days` | `int` | `0` |
| `value` | `str` | `''` |
| `reason` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `broker_rotate`.

## Around this group

← previous in the group: [`broker_issue`](op-broker_issue)

→ next in the group: [`sso_login`](op-sso_login)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_broker_rotate` in `src/ragraf/facade.py:9327` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
