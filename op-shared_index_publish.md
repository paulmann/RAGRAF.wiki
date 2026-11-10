# shared_index_publish

Open or close the corpus publication, or change a client's admission.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `shared-index` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | none — this operation is not exposed as a tool |
| **CLI** | not a `query` name — see [05 · CLI Reference](05-CLI-Reference) for the subcommand that reaches it |

## Parameters

| Name | Type | Default |
|---|---|---|
| `action` | `str` | `'open'` |
| `label` | `str` | `''` |
| `port` | `int` | `0` |
| `note` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `shared_index_publish`.

## Around this group

← previous in the group: [`shared_index_status`](op-shared_index_status)

→ next in the group: [`shared_index_query`](op-shared_index_query)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_shared_index_publish` in `src/ragraf/facade.py:9112` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
