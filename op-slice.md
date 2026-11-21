# slice

Structural slice: nodes + edges + lines, WITHOUT function bodies (FT-19).

| | |
|---|---|
| **Group** | [Code graph](04-Operations-Reference#code-graph) |
| **Edition** | community — works without a licence |
| **Capability** | `graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_slice` · read-only · idempotent · requires `fqn` |
| **CLI** | `ragraf -p <config> query slice …` |

## Why it exists

A structural slice gives the nodes, lines and edges around a symbol without the bodies of functions, which is what makes it cheap enough to hand to a model. It is the answer to "what is connected to this" when the text itself is not wanted.

## What it solves

- See the structure around a symbol at a fraction of the tokens a body listing costs.
- Walk backwards or forwards from the node, with the direction stated.
- Keep every edge accompanied by its evidence.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query slice --fqn src/app/service.py:make_order
```

The same call through MCP: `ragraf_slice(fqn=…)`.

The call was made on the demo corpus and was refused: **refused: the revision is degraded, so the code properties (PDG/DDG) were not built and no slice exists**

A refusal is part of the contract: the operation names why it cannot answer instead of returning an empty result that would read like "nothing exists".


## Parameters

| Name | Type | Default |
|---|---|---|
| `fqn` | `str` | required |
| `direction` | `str` | `'back'` |
| `limit` | `int` | `200` |
| `min_confidence` | `float \| None` | `None` |

## What it returns

Result keys visible in the code: `direction`, `evidence`, `node_count`, `nodes`, `note`, `target`.

The body also writes these fields into the answer envelope itself (`extra`): `capability`, `capability_reason`, `next_action`, `target_external`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `evidence_mod.summarize`, `util.next_action` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `capability`, `capability_reason`, `next_action`, `target_external` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query slice]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[evidence_mod.summarize]
  Call1[util.next_action]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Code graph** group is stated once, on the [reference page](04-Operations-Reference#code-graph). It is a sentence about the group, so it is not repeated here as if it were a sentence about `slice`.

## Around this group

← previous in the group: [`impact`](op-impact)

→ next in the group: [`edge_evidence`](op-edge_evidence)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Code graph](04-Operations-Reference#code-graph)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_slice` in `src/ragraf/facade.py:3980` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_slice`, `docs/02_architecture/ARCHITECTURE.md:461`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
