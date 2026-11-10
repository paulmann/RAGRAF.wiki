# doc_get

Text by document address, with provenance: from the index or from disk.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | community — works without a licence |
| **Capability** | `documents` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_get` · read-only · idempotent · requires `locator` |
| **CLI** | `ragraf -p <config> query doc_get …` |

## Why it exists

Order matters here. The index is asked first: it answers fast and belongs to the same revision as the other facts. If the address is not in the revision, the document is parsed again by the same reader and the source is named `disk`. That way "the address is stale" is never passed off as "there is no address".

## What it solves

- Read text by a document address obtained from a search hit.
- See whether the text came from the index or from disk.
- Keep one reader for both paths, so an answer cannot differ by where the text was taken from.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query doc_get --locator README.md:14
```

The same call through MCP: `ragraf_doc_get(locator=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "doc_get",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "index",
 "found": true,
 "result": {
  "locator": "README.md:14",
  "path": "README.md",
  "doc_id": "14d42449282f9ad06edf40ed48d0e58e7bd5c653",
  "kind": "section",
  "parts": 1,
  "text": "How orders are built",
  "extraction_status": "ok",
  "vector_chars": 20,
  "source": "index",
  "provenance": {
   "budget_max_tokens": 1200,
   "reader": "text",
   "reader_version": "docread/1",
   "tokens_estimate": "ceil(chars/4.2)"
  },
  "structure": {
   "heading_chain": [
    "Demo corpus",
    "How orders are built"
   ],
   "level": 2
  },
  "validity": "current",
  "version_id": "a27e34f0b20e467b13c32d9fe60916443406e7c5",
  "superseded": false,
  "superseded_by": "",
  "validity_source": "unknown",
  "validity_warnings": []
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `locator` | `str` | required |
| `with_provenance` | `bool` | `True` |
| `asof` | `str \| None` | `None` |

## What it returns

Result keys visible in the code: `doc_id`, `extraction_status`, `kind`, `locator`, `parts`, `path`, `source`, `text`, `vector_chars`.

The body also writes these fields into the answer envelope itself (`extra`): `evidence`, `resolved`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | no module function: the body computes the answer itself |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision; a missing index is refused by name (`_no_index`) instead of raising |
| Writes | `evidence`, `resolved`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `doc_search`, `doc_asof` |

```mermaid
flowchart TD
  Start[query doc_get]
  Rev{index revision}
  NoIndex[refused: no index]
  Body[operation body]
  Found{found}
  Empty[empty result + suggest: doc_search doc_asof]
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

The boundary of the whole **Documents** group is stated once, on the [reference page](04-Operations-Reference#documents). It is a sentence about the group, so it is not repeated here as if it were a sentence about `doc_get`.

## Around this group

← previous in the group: [`doc_search`](op-doc_search)

→ next in the group: [`doc_status`](op-doc_status)

[The full table with all 79 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Documents](04-Operations-Reference#documents)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_doc_get` in `src/ragraf/facade.py:6318` (line numbers as of 0.11.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_doc_get`, `src/ragraf/facade.py:6318`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
