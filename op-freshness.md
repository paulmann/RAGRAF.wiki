# freshness

Index freshness: whether the corpus checksum matches the code.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_freshness` · may change state · idempotent · can reach outside the machine |
| **CLI** | `ragraf -p <config> query freshness …` |

## Why it exists

The point of the operation is a direct answer to one question: can the facts be trusted right now. It compares the corpus checksum with the code, and with `force=true` it skips the cache, which is what is needed right after an edit to confirm that reindexing actually happened.

## What it solves

- Decide whether to trust the index before quoting a fact from it.
- Confirm a reindex by bypassing the cache.
- See a stale index as a stated state rather than inferring it from wrong answers.

## How to use it

Command line: `ragraf -p <config> query freshness`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query freshness
```

The same call through MCP: `ragraf_freshness()`.

**No executed example.** This operation changes state, and an example is not worth a write.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `force` | `bool` | `False` |
| `auto_reindex` | `bool` | `True` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `watch_mod.check` |
| Guarded by | nothing: no licence gate and no revision check, the body answers directly |
| Writes | nothing outside its own answer |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query freshness]
  Call0[watch_mod.check]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `freshness`.

## Around this group

← previous in the group: [`route`](op-route)

→ next in the group: [`repo_map`](op-repo_map)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_freshness` in `src/ragraf/facade.py:2485` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_freshness`, `src/ragraf/facade.py:2485`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
