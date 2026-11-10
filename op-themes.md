# themes

Themes of the document graph: participants, addresses and a summary, where one exists.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `doc-graph` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_themes` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query themes …` |

## Why it exists

A theme is a group of entities that occur together more often than chance (`themes.build`). The clusters are deterministic: the same layer gives the same `theme_id` on any machine, so themes are comparable between revisions. The summary is the single paid part — without a model there is none, and that is stated as `summary=null` with a reason in `degraded` rather than as an empty string.

## What it solves

- See which subjects the document corpus groups itself into.
- Compare themes between revisions, because identifiers are stable.
- Read a missing summary as a stated absence with its reason.
- Check every theme through the citations attached to its participants.

## How to use it

Command line: `ragraf -p <config> query themes`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query themes
```

The same call through MCP: `ragraf_themes()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `scope` | `str \| None` | `None` |
| `limit` | `int` | `20` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `degraded`, `limits_declared`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `themes_mod.describe_degraded`, `themes_mod.read` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `degraded`, `limits_declared` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query themes]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[themes_mod.describe_degraded]
  Call1[themes_mod.read]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `themes`.

## Around this group

← previous in the group: [`doc_relations`](op-doc_relations)

→ next in the group: [`global_overview`](op-global_overview)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_themes` in `src/ragraf/facade.py:5958` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_themes`, `src/ragraf/facade.py:5958`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
