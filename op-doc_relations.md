# doc_relations

Document links through shared entities: addresses on both sides.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `doc-graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_relations` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query doc_relations …` |

## Why it exists

Two documents that mention the same entity are related, and the relation is only usable when both sides have an address. Exactly one input is accepted (`doc` or `entity`): both at once is a call error rather than "the first one was taken", because the two inputs mean different answers.

## What it solves

- Find documents connected to another document through shared entities.
- Get addresses on both sides of every relation.
- Be told when the call itself is wrong instead of receiving a guess.

## How to use it

Command line: `ragraf -p <config> query doc_relations`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query doc_relations
```

The same call through MCP: `ragraf_doc_relations()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `doc` | `str \| None` | `None` |
| `entity` | `str \| None` | `None` |
| `limit` | `int` | `50` |
| `asof` | `str \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `limits_declared`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `docgraph_ops.doc_relations` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `limits_declared`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `doc_asof`, `doc_search` |

```mermaid
flowchart TD
  Start[query doc_relations]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[docgraph_ops.doc_relations]
  Found{found}
  Empty[empty result + suggest: doc_asof doc_search]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_relations`.

## Around this group

← previous in the group: [`entity_neighbors`](op-entity_neighbors)

→ next in the group: [`themes`](op-themes)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_relations` in `src/ragraf/facade.py:6291` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_doc_relations`, `src/ragraf/facade.py:6291`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
