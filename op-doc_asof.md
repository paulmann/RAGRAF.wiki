# doc_asof

Search across documents valid on a date (the validity interval).

| | |
|---|---|
| **Group** | [Provenance and staleness](04-Operations-Reference#provenance-and-staleness) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `provenance` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_asof` · read-only · idempotent · requires `query`, `date` |
| **CLI** | `ragraf -p <config> query doc_asof …` |

## Why it exists

The date filter is the same chunk selection plus one condition on the document version, so it runs through `doc_search` instead of a second search path. A second path would diverge from the first on the first edit — ranking, trimming, the shape of the answer — and "two operations search differently" would become a defect visible only by comparison. One implementation stays, and `doc_asof` adds the DATE and changes the operation name.

## What it solves

- Find what the documents said as of a date, using the validity interval instead of the current text.
- Keep the index state separate from document validity: `index_rev` is named on its own.
- Keep documents without a declared interval: they are returned with `validity="unknown"` rather than dropped.

## How to use it

Command line: `ragraf -p <config> query doc_asof --query <query> --date <date>`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query doc_asof --query <query> --date <date>
```

The same call through MCP: `ragraf_doc_asof(query=…, date=…)`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `query` | `str` | required |
| `date` | `str` | required |
| `limit` | `int` | `20` |
| `kind` | `str \| None` | `None` |
| `with_text` | `bool` | `True` |
| `text_width` | `int` | `240` |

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
| Empty answer | yes, and names where to go instead: `doc_search`, `doc_status` |

```mermaid
flowchart TD
  Start[query doc_asof]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: doc_search doc_status]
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

The boundary of the whole **Provenance and staleness** group is stated once, on the [reference page](04-Operations-Reference#provenance-and-staleness). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_asof`.

## Around this group

← this is the first operation of the group

→ next in the group: [`dependents`](op-dependents)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Provenance and staleness](04-Operations-Reference#provenance-and-staleness)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_asof` in `src/ragraf/facade.py:6578` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_doc_asof`, `src/ragraf/facade.py:6578`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
