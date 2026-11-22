# dead_code

Files and routines with no references and outside reachability (P1-2).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_dead_code` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query dead_code …` |

## Why it exists

A verdict of "dead" is expensive to get wrong, so it is pronounced only when two independent checks agree: no incoming edges in the graph AND no literal mention of the path in the text of other files. Files that are themselves entry points — a script with a shebang — are never called dead, because a runnable scenario is supposed to have no incoming references.

## What it solves

- Find files and routines that nothing refers to and nothing reaches.
- See the candidates that were cleared: `refuted` holds those excused by a found reference, which shows the check withdraws a verdict on evidence instead of inventing one.
- Read `unproven` before deleting anything: it lists files whose calls could not be bound (`evidence_kind="external_call"`), and "no reference found" is not the same fact as "the reference was not built". Since 0.13.0 such files are never put in the verdict.
- Trust the double condition rather than a single signal.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query dead_code
```

The same call through MCP: `ragraf_dead_code()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "dead_code",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "files": [
   {
    "path": "README.md",
    "lang": "markdown",
    "lines": 22,
    "entrypoint_kinds": [],
    "checked_count": 3
   },
   {
    "path": "pyproject.toml",
    "lang": "toml",
    "lines": 0,
    "entrypoint_kinds": [],
    "checked_count": 3
   },
   "... 4 more"
  ],
  "files_candidates": 8,
  "files_checked": 8,
  "files_not_checked": 0,
  "refuted": [
   {
    "path": "migrations/001_init.sql",
    "referenced_by": []
   },
   {
    "path": "src/app/cli.py",
    "referenced_by": []
   }
  ],
  "symbols": [
   {
    "path": "src/app/repository.py",
    "line": 9,
    "name": "user_by_id",
    "kind": "function",
    "fqn": "src/app/repository.py:user_by_id"
   },
   {
    "path": "src/app/repository.py",
    "line": 17,
    "name": "save_order",
    "kind": "function",
    "fqn": "src/app/repository.py:save_order"
   },
   "... 12 more"
  ],
  "entrypoints": 3,
  "reachable_files": 1,
  "notes_count": 1
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `scope` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `candidates`, `checked`, `evidence`, `note`, `suggest`, `unproven_count`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `candidates`, `checked`, `evidence`, `note`, `suggest`, `unproven_count` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query dead_code]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Body
  Body --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `dead_code`.

## Around this group

← previous in the group: [`entrypoints`](op-entrypoints)

→ next in the group: [`excludes`](op-excludes)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_dead_code` in `src/ragraf/facade.py:8077` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_dead_code`, `src/ragraf/facade.py:8077`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
