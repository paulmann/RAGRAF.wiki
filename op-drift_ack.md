# drift_ack

Acknowledging deltas: appending an ack, WITHOUT deleting the entry (FT-36).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_drift_ack` · may change state · idempotent · requires `entry_ids` |
| **CLI** | `ragraf -p <config> query drift_ack …` |

## Why it exists

A drift record is not deleted when it is accepted: accepting means appending an acknowledgement, so the history of what was known, and when, survives. That is why the operation writes an `ack` and never removes the entry.

## What it solves

- Mark deltas as taken into account without losing the record.
- Keep the ledger append-only, so a later reader can see when a delta was accepted.
- Attach a note to the acknowledgement.

## How to use it

Command line: `ragraf -p <config> query drift_ack --entry_ids <entry_ids>`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query drift_ack --entry_ids <entry_ids>
```

The same call through MCP: `ragraf_drift_ack(entry_ids=…)`.

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `entry_ids` | `list[int]` | required |
| `note` | `str \| None` | `None` |
| `by_whom` | `str` | `'agent'` |

## What it returns

Result keys visible in the code: `acked`, `requested`.

The body also writes these fields into the answer envelope itself (`extra`): `note`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.dumps`, `util.now_iso` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `note` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query drift_ack]
  Call0[util.dumps]
  Call1[util.now_iso]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `drift_ack`.

## Around this group

← previous in the group: [`drift_report`](op-drift_report)

→ this is the last operation of the group

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_drift_ack` in `src/ragraf/facade.py:8048` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_drift_ack`, `docs/02_architecture/ARCHITECTURE.md:469`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
