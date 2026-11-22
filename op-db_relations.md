# db_relations

Table relations: declared and inferred from names, kept separate.

| | |
|---|---|
| **Group** | [Databases](04-Operations-Reference#databases) |
| **Edition** | community — works without a licence |
| **Capability** | `db-live` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_db_relations` · read-only · idempotent · can reach outside the machine · requires `table` |
| **CLI** | `ragraf -p <config> query db_relations …` |

## Why it exists

A relation declared by a foreign key and a relation inferred from column names are not the same fact, and mixing them would make an inference look like a constraint. The answer keeps `stated` and `derived` apart, so a reader knows which one a join can rely on.

## What it solves

- See the declared relations of a table.
- See the relations inferred from names, kept apart from the declared ones.
- Decide whether a join is guaranteed by the schema or only plausible.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query db_relations --table orders
```

The same call through MCP: `ragraf_db_relations(table=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "db_relations",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "none",
 "found": false,
 "result": {
  "stated": [],
  "derived": []
 },
 "limits_count": 2
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `table` | `str` | required |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `evidence`, `note`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `db_ops.relations` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `evidence`, `note` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query db_relations]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[db_ops.relations]
  Found{found}
  Empty[empty result]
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

The boundary of the whole **Databases** group is stated once, on the [reference page](04-Operations-Reference#databases). It is a sentence about the group, so it is not repeated here as if it were a sentence about `db_relations`.

## Around this group

← previous in the group: [`db_table`](op-db_table)

→ next in the group: [`db_sample`](op-db_sample)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Databases](04-Operations-Reference#databases)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_db_relations` in `src/ragraf/facade.py:1496` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_db_relations`, `src/ragraf/facade.py:1496`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
