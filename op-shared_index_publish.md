# shared_index_publish

Open or close the corpus publication, or change a client's admission.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `shared-index` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Why it exists

Opening an index outwards and granting a client access are different decisions of the owner, and one must not follow from the other, so `action` separates them: `open`, `close`, `grant`, `revoke`. The default port comes from the module, where 0 means "as declared" rather than "any free port", and the default binding is loopback — reaching the network requires an explicit flag of the server (`--allow-network`), not a value in the publication state.

## What it solves

- Open or close the publication of a corpus as a separate decision.
- Grant or revoke access for a client without changing the publication.
- Rely on a loopback binding unless the server was started with `--allow-network`.

## How to use it

The operation has neither a `query` name nor an MCP tool in this build. [05 · CLI Reference](05-CLI-Reference) lists it among the methods of closed layers, together with the refusal it answers with.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `action` | `str` | `'open'` |
| `label` | `str` | `''` |
| `port` | `int` | `0` |
| `note` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `acl_count`, `published`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `acl_count`, `published` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query shared_index_publish]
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

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `shared_index_publish`.

## Around this group

← previous in the group: [`shared_index_status`](op-shared_index_status)

→ next in the group: [`shared_index_query`](op-shared_index_query)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_shared_index_publish` in `src/ragraf/facade.py:9416` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_shared_index_publish`, `src/ragraf/facade.py:9416`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
