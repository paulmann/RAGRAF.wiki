# task_set

Naming the current task (`RAGRAF_TASK` without a client).

| | |
|---|---|
| **Group** | [Corpus administration](04-Operations-Reference#corpus-administration) |
| **Edition** | community — works without a licence |
| **Capability** | `audit` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | `ragraf -p <config> query task_set …` |

## Why it exists

A `RAGRAF_TASK` variable is set at the START of a process, and a client starts the MCP server once per session, so the task cannot be named in its environment later. Therefore the agent names it with one call, and the state is shared between processes — the MCP server, the CLI and the hook all read it — so one named task collects every access to the index, whichever way it comes.

## What it solves

- Name the current task after the process has started.
- Have every path — MCP, CLI, hook — attribute its calls to the same task.
- Clear the label with an empty name or `clear=true`, so calls go without a task rather than under someone else's.

## How to use it

Command line: `ragraf -p <config> query task_set`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query task_set
```

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `name` | `str \| None` | `None` |
| `clear` | `bool` | `False` |

## What it returns

Result keys visible in the code: `changed`, `cleared`, `env_var`, `previous`, `root`, `state_file`, `task`, `ttl_seconds`.

The body also writes these fields into the answer envelope itself (`extra`): `note`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `gate_mod.state`, `gate_mod.state_path` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | `note` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query task_set]
  Call0[gate_mod.state]
  Call1[gate_mod.state_path]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus administration** group is stated once, on the [reference page](04-Operations-Reference#corpus-administration). It is a sentence about the group, so it is not repeated here as if it were a sentence about `task_set`.

## Around this group

← previous in the group: [`notes`](op-notes)

→ next in the group: [`task_stats`](op-task_stats)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus administration](04-Operations-Reference#corpus-administration)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_task_set` in `src/ragraf/facade.py:5802` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_task_set`, `src/ragraf/facade.py:5802`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
