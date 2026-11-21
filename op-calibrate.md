# calibrate

Threshold calibration (FT-11 of the specification).

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | `ragraf -p <config> query calibrate …` |

## Why it exists

Confidence thresholds are numbers the index uses to decide what counts as a link, so they have to be recomputed when the corpus or the parser changes rather than left at the values they were shipped with. This operation recomputes thresholds and confidence levels and records them in `calibration`.

## What it solves

- Recompute the thresholds after a change of parser or corpus.
- Write the new calibration down, so later answers can be read against it.
- Keep threshold values derived from measurement rather than from defaults.

## How to use it

Command line: `ragraf -p <config> query calibrate`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query calibrate
```

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `kind` | `str` | `'confidence'` |
| `samples` | `dict \| None` | `None` |

## What it returns

Result keys visible in the code: `kind`, `note`, `params`, `sample_size`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.dumps`, `util.now_iso` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | nothing outside its own answer |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query calibrate]
  Call0[util.dumps]
  Call1[util.now_iso]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `calibrate`.

## Around this group

← previous in the group: [`gate`](op-gate)

→ this is the last operation of the group

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_calibrate` in `src/ragraf/facade.py:8072` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_calibrate`, `docs/02_architecture/ARCHITECTURE.md:471`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
