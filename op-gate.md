# gate

Gate decision on a tool call: allow / ask / deny.

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | `ragraf -p <config> query gate …` |

## Why it exists

The gate is installed by the DSH `PreToolUse` hook and receives `tool_name`, `tool_input`, `cwd` and `session_id`. The operation returns the same decision as the hook and records it in the gate state, because a "gate check" that disagreed with what the gate does would be worthless. Its limits are stated: it does not rewrite the command (the hook protocol applies no `updatedInput`), does not read the conversation and does not reindex the corpus — only a cheap freshness check.

## What it solves

- Ask for the decision a tool call would receive: allow, ask or deny.
- See the same decision the hook would make, not a parallel opinion.
- Know the limits before relying on it: no command rewrite, no conversation history, no reindexing.

## How to use it

Command line: `ragraf -p <config> query gate`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query gate
```

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `payload` | `dict \| str \| None` | `None` |
| `mode` | `str \| None` | `None` |

## What it returns

Result keys visible in the code: `counters`, `hook`, `note`.

The body also writes these fields into the answer envelope itself (`extra`): `verdict`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `gate_mod.handle_payload`, `gate_mod.state` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `verdict` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query gate]
  Call0[gate_mod.handle_payload]
  Call1[gate_mod.state]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Call1
  Call1 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `gate`.

## Around this group

← previous in the group: [`quality_prune`](op-quality_prune)

→ next in the group: [`calibrate`](op-calibrate)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_gate` in `src/ragraf/facade.py:5442` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_gate`, `src/ragraf/facade.py:5442`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
