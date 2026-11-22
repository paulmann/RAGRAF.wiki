# duplicates

File copies: "one name with numbers" groups and byte-identical ones (P1-2).

| | |
|---|---|
| **Group** | [Corpus structure](04-Operations-Reference#corpus-structure) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_duplicates` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query duplicates …` |

## Why it exists

`Files.php` … `Files7.php` and `import.pl` / `import1.pl` / `import2.pl` are copies that diverged through edits. The standard collapse in `dedupe.py` does not see them: it compares sha256 and serves the corpus checksum, not a human answer. Here groups are built by NAME and confirmed by text similarity, and the principal file is chosen by facts: entry point, then reachability, then the number of incoming references, then the path.

## What it solves

- Find families of copies that differ in bytes, which a checksum comparison cannot group.
- Learn which file in a family is the live one, with the choice justified by facts rather than by the newest date.
- See the evidence of activity: code references (`include`) and path mentions in markup or scripts, each with `path:line`.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query duplicates
```

The same call through MCP: `ragraf_duplicates()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "duplicates",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "groups": [
   {
    "kind": "same_name",
    "primary": "web/order.php",
    "members": [
     "web/order.php",
     "web/order2.php"
    ],
    "member_details": [],
    "evidence": {},
    "sha256_12": "",
    "family": "web/order.php",
    "similarity": {}
   }
  ],
  "groups_total": 1,
  "truncated": 0,
  "files_checked": 11
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `scope` | `str \| None` | `None` |
| `limit` | `int` | `100` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `files_checked`, `groups_total`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `files_checked`, `groups_total`, `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query duplicates]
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

The boundary of the whole **Corpus structure** group is stated once, on the [reference page](04-Operations-Reference#corpus-structure). It is a sentence about the group, so it is not repeated here as if it were a sentence about `duplicates`.

## Around this group

← this is the first operation of the group

→ next in the group: [`entrypoints`](op-entrypoints)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Corpus structure](04-Operations-Reference#corpus-structure)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_duplicates` in `src/ragraf/facade.py:8044` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_duplicates`, `src/ragraf/facade.py:8044`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
