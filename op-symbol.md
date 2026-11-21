# symbol

A symbol: kind, file, lines, signature.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_symbol` · read-only · idempotent · requires `name` |
| **CLI** | `ragraf -p <config> query symbol …` |

## Why it exists

A name seen in a search hit is not yet a definition. This operation returns the node or nodes behind that name: kind, file, line range, signature and who declared it. When several symbols share a name, `path` picks the one meant.

## What it solves

- Turn a name from a hit or from memory into a definition with an address.
- Separate same-named symbols in different files.
- Take the identifier that the graph operations ask for as input.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query symbol --name digest
```

The same call through MCP: `ragraf_symbol(name=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "symbol",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": [
  {
   "node_id": "047083f81a0ad6d938a1c095e1c4d7ba4892b47f",
   "kind": "function",
   "name": "digest",
   "fqn": "src/app/utils.py:digest",
   "path": "src/app/utils.py",
   "start_line": 6,
   "end_line": 8,
   "signature": "def digest(text: str) -> str:",
   "props": {
    "lang": "python",
    "grammar_node": "function_definition",
    "body_sha": "621d83f6fc6868e4"
   },
   "signature_params": [],
   "signature_truncated": false
  }
 ],
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `name` | `str` | required |
| `path` | `str \| None` | `None` |
| `limit` | `int` | `20` |
| `answer` | `bool` | `False` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `search`, `live_read` |

```mermaid
flowchart TD
  Start[query symbol]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: search live_read]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Body
  Body --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `symbol`.

**But one sentence of it is about this operation**, and it applies to every call of `symbol`:

> A symbol is found by name, so a rename without reindexing yields the old picture.

## Around this group

← previous in the group: [`search_multi`](op-search_multi)

→ next in the group: [`references`](op-references)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_symbol` in `src/ragraf/facade.py:3654` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_symbol`, `docs/02_architecture/ARCHITECTURE.md:456`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
