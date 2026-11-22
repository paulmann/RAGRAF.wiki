# shared_index_query

Put a question to a published index at its address.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `shared-index` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Why it exists

The access token is read ONLY from the environment variable `RAGRAF_SHARE_TOKEN`, never from a parameter: a parameter lands in the access journal (as a digest of the primary argument), and a secret must not end up there. The freshness of the remote index arrives in `result.freshness` and is repeated in `extra.remote`, so the client sees that the answer describes the state of the code on the owner's machine, not its own.

## What it solves

- Ask a published index a question by its address.
- Keep the token out of the journal by passing it through the environment.
- Check whose code the answer describes before quoting it.

## How to use it

The operation has neither a `query` name nor an MCP tool in this build. [05 · CLI Reference](05-CLI-Reference) lists it among the methods of closed layers, together with the refusal it answers with.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `operation` | `str` | required |
| `params` | `dict \| None` | `None` |
| `url` | `str` | `''` |
| `timeout` | `float` | `30.0` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `local_freshness`, `refused`, `remote`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `local_freshness`, `refused`, `remote` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query shared_index_query]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Body[operation body]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Body
  Body --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `shared_index_query`.

## Around this group

← previous in the group: [`shared_index_publish`](op-shared_index_publish)

→ next in the group: [`broker_issue`](op-broker_issue)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_shared_index_query` in `src/ragraf/facade.py:9564` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_shared_index_query`, `src/ragraf/facade.py:9564`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
