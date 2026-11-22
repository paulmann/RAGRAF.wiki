# entity_neighbors

An entity's neighbours in the document graph: each with the address of its citation.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `doc-graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_entity_neighbors` · read-only · idempotent · requires `entity` |
| **CLI** | `ragraf -p <config> query entity_neighbors …` |

## Why it exists

An entity taken out of its context is a name, not a fact. This operation returns its neighbours in the document graph, each with the address of the citation that connects it. The capability is declared by Pro (`doc-graph`), so on Community the call is refused by the edition layer, naming the edition needed, before the layer is read — the check sits in the shared facade wrapper, so a new operation cannot forget it.

## What it solves

- Walk from an entity to the documents and entities related to it.
- Get a citation address for every neighbour, so the relation can be checked.
- Read a licence refusal as a refusal, not as an empty graph.

## How to use it

Command line: `ragraf -p <config> query entity_neighbors --entity <entity>`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query entity_neighbors --entity <entity>
```

The same call through MCP: `ragraf_entity_neighbors(entity=…)`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `entity` | `str` | required |
| `depth` | `int` | `1` |
| `kind` | `str` | `'entity'` |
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
| Calls | `docgraph_ops.entity_neighbors` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `limits_declared`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `doc_asof`, `doc_search` |

```mermaid
flowchart TD
  Start[query entity_neighbors]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[docgraph_ops.entity_neighbors]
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

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `entity_neighbors`.

## Around this group

← previous in the group: [`doc_ocr`](op-doc_ocr)

→ next in the group: [`doc_relations`](op-doc_relations)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_entity_neighbors` in `src/ragraf/facade.py:6270` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_entity_neighbors`, `src/ragraf/facade.py:6270`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
