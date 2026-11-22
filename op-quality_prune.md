# quality_prune

Thinning the quality-run journal: a copy, a confirmation, entry numbers.

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `quality-loop` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_quality_prune` · changes state |
| **CLI** | `ragraf -p <config> query quality_prune …` |

## Why it exists

The limit `QUALITY_RUN_SOFT_LIMIT` has been declared for a long time, but deleting old runs is irreversible and the decision belongs to a person: automatic rotation would erase the very evidence used to argue that something got worse. So the default is a dry run, nothing is deleted without `confirm`, and a copy of the journal is taken before any deletion.

## What it solves

- See what would be removed before anything is removed.
- Delete only the `quality_run` rows named explicitly: the neighbouring journals — drift history, revisions, events — are never touched.
- Rely on the default of `keep`: when it is absent the number comes from the journal limit (`quality.prune_keep_default`, one twenty-fifth of `QUALITY_RUN_SOFT_LIMIT`), not from a second independent number.

## How to use it

Command line: `ragraf -p <config> query quality_prune`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query quality_prune
```

The same call through MCP: `ragraf_quality_prune()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `keep` | `int \| None` | `None` |
| `dry_run` | `bool` | `True` |
| `confirm` | `bool` | `False` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `backup`, `deleted`, `dry_run`, `over_limit`, `suggest`, `would_delete`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `quality_mod.prune` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `backup`, `deleted`, `dry_run`, `over_limit`, `suggest`, `would_delete` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query quality_prune]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[quality_mod.prune]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `quality_prune`.

## Around this group

← previous in the group: [`quality_pair`](op-quality_pair)

→ next in the group: [`gate`](op-gate)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_quality_prune` in `src/ragraf/facade.py:9450` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_quality_prune`, `src/ragraf/facade.py:9450`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
