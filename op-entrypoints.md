# entrypoints

Entry points and file reachability (P1-2).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_entrypoints` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query entrypoints …` |

## Why it exists

The question "which files actually run and which lie dead" is asked first on real projects: next to the working `import.pl` sit `import1.pl`, `import2.pl` and `import_stdin.pl`, and next to `Files7.php` sit six of its copies. That used to be settled by reading listings and JavaScript by hand.

## What it solves

- See which files are entry points, with the kind separated because the kinds differ in strength: `route`, `http`, `endpoint` (a markup reference, not a code call) and `cli`.
- Follow reachability from the entry points instead of assuming that a linked file runs.
- Ask about one file with `path` and get its verdict, its reachability and who refers to it.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query entrypoints
```

The same call through MCP: `ragraf_entrypoints()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "entrypoints",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "entrypoints": [
   {
    "path": "src/app/cli.py",
    "kinds": [
     "cli"
    ],
    "reachable": false,
    "incoming_refs": 0,
    "lang": "python",
    "evidence": []
   },
   {
    "path": "web/order.php",
    "kinds": [
     "endpoint",
     "http"
    ],
    "reachable": false,
    "incoming_refs": 0,
    "lang": "php",
    "evidence": []
   },
   "... 1 more"
  ],
  "entrypoints_total": 3,
  "files_total": 11,
  "reachable_total": 1,
  "by_kind": {
   "cli": 1,
   "endpoint": 1,
   "http": 2
  },
  "notes_count": 1
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `path` | `str \| None` | `None` |
| `scope` | `str \| None` | `None` |
| `limit` | `int` | `200` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `evidence`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.to_posix` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `evidence`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query entrypoints]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.to_posix]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `entrypoints`.

## Around this group

← previous in the group: [`duplicates`](op-duplicates)

→ next in the group: [`dead_code`](op-dead_code)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_entrypoints` in `src/ragraf/facade.py:7944` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_entrypoints`, `src/ragraf/facade.py:7944`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
