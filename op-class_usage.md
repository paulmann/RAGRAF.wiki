# class_usage

Presentation classes: where each is defined, where used, what diverges.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `schema` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_class_usage` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query class_usage …` |

## Why it exists

A styling class is the object most often checked when editing an interface: does the style exist, where else is it used, will a button be left unstyled. Without this operation an agent searches class names as text and misses the mismatches.

## What it solves

- Find classes used in markup but never described in the styles — a real class of defects, because the page still renders with the browser's default styling and nothing breaks at run time.
- Find classes described in the styles and used nowhere.
- Ask about one class by name, or take the list by mode (`all`, `missing`, `unused`).

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query class_usage --mode missing
```

The same call through MCP: `ragraf_class_usage()`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "class_usage",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "mode": "missing",
  "classes": [
   {
    "name": "order-list",
    "defined_count": 0,
    "used_count": 1,
    "first_at": "web/order.php:26"
   }
  ],
  "count": 1
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `name` | `str \| None` | `None` |
| `limit` | `int` | `200` |
| `mode` | `str` | `'all'` |

## What it returns

Result keys visible in the code: `class`, `classes`, `count`, `defined`, `defined_count`, `mode`, `note`, `status`, `used`, `used_count`.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.loads` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query class_usage]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.loads]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `class_usage`.

## Around this group

← previous in the group: [`policy_trace`](op-policy_trace)

→ next in the group: [`routes`](op-routes)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_class_usage` in `src/ragraf/facade.py:7446` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_class_usage`, `src/ragraf/facade.py:7446`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
