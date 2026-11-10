# quality_trace

Trace of a confirmed failure: record it, show it, replay it.

| | |
|---|---|
| **Group** | [Index quality](04-Operations-Reference#index-quality) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `quality-loop` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_quality_trace` · may change state · idempotent |
| **CLI** | `ragraf -p <config> query quality_trace …` |

## Parameters

| Name | Type | Default |
|---|---|---|
| `action` | `str` | `'list'` |
| `case_id` | `str` | `''` |
| `trace_id` | `int` | `0` |
| `session` | `str` | `''` |
| `label` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the boundaries below say where it stops.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Index quality** group is stated once, on the [reference page](04-Operations-Reference#index-quality). It is a sentence about the group, so it is not repeated here as if it were a sentence about `quality_trace`.

## Around this group

← this is the first operation of the group

→ next in the group: [`quality_suite`](op-quality_suite)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Index quality](04-Operations-Reference#index-quality)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_quality_trace` in `src/ragraf/facade.py:8705` (line numbers as of 0.10.0 + unreleased changes); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`. Nothing on this page is written by hand.*
