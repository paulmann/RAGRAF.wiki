# siem_export

Exporting journals to an external SIEM after a cursor.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `siem-export` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_siem_export` · may change state · can reach outside the machine |
| **CLI** | `ragraf -p <config> query siem_export …` |

## Why it exists

Only metadata leaves: who, when, operation, result, reason of refusal, duration. Values of secrets are never exported, and the free text `detail` of the access journal is not exported at all — "we hope there is no secret in it" is not a proof. The cursor moves only after a successful delivery, otherwise a network failure would lose records, while a retry would duplicate what was already delivered.

## What it solves

- Ship the audit journal to an external SIEM after a cursor.
- Keep secret values and free text out of the export.
- Rely on exactly-once delivery across a network failure.

## How to use it

Command line: `ragraf -p <config> query siem_export`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query siem_export
```

The same call through MCP: `ragraf_siem_export()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `source` | `str` | `'all'` |
| `limit` | `int` | `0` |
| `dry_run` | `bool` | `False` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `siem_mod.export` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query siem_export]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[siem_mod.export]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `siem_export`.

## Around this group

← previous in the group: [`sso_map_roles`](op-sso_map_roles)

→ next in the group: [`siem_test`](op-siem_test)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_siem_export` in `src/ragraf/facade.py:8927` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_siem_export`, `src/ragraf/facade.py:8927`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
