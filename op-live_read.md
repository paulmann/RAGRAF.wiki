# live_read

Reading the current file, highlighting what differs from the index (FT-31).

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | community — works without a licence |
| **Capability** | `search` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_live_read` · read-only · idempotent · can reach outside the machine · requires `path` |
| **CLI** | `ragraf -p <config> query live_read …` |

## Why it exists

The index stores chunks, not whole files, so a line-by-line difference against it cannot exist; the difference is stated as `changed_since_index` by sha256. The `context` parameter used to be accepted and influenced nothing, and a measurement on 28.10.2026 found it the only empty promise in the surface declared at that time, so it was removed rather than left declared.

## What it solves

- Read the current file, not the indexed copy, and learn in the same answer whether it changed since indexing.
- Trust the difference signal for what it is: a hash comparison, not a diff.
- Rely on the declaration: what the operation offers is what it does.

## How to use it

The call that produced the answer below, as a command line:

```
$ ragraf -p demo-corpus.yaml query live_read --path src/app/utils.py
```

The same call through MCP: `ragraf_live_read(path=…)`.

The answer below was captured on the demo corpus, not written for the page:

```json
{
 "op": "live_read",
 "index_rev": "rev-0002",
 "capability": "degraded",
 "provenance": "live",
 "found": true,
 "result": {
  "path": "src/app/utils.py",
  "requested": {
   "start": 1,
   "end": 18
  },
  "total_lines": 18,
  "text": "\"\"\"Small helpers shared by the demo modules.\"\"\"\n\nimport hashlib\n\n\ndef digest(text: str) -> str:\n    \"\"\"Stable digest of a text, used for cache keys.\"\"\"\n    return hashlib.sha256(text.encode(\"utf-8\")).hexdigest()\n\n\ndef chunk(items: list[str], size: int = 2) -> list[list[str]]:\n    \"\"\"Split a list into fixed-size groups.\"\"\"\n    return [items[index:index + size] for index in range(0, len(items), size)]\n\n\ndef slugify(title: str) -> str:\n    \"\"\"Turn a title into a file name.\"\"\"\n    return \"-\".join(title.lower().split())",
  "sha256_now": "98d45d1fb43b53a2f705289bb6605e9063e2ca6d27e8e349ebbcc8adf8cd2a84",
  "sha256_index": "98d45d1fb43b53a2f705289bb6605e9063e2ca6d27e8e349ebbcc8adf8cd2a84",
  "changed_since_index": false
 },
 "limits_count": 1
}
```

The call succeeded. The answer is trimmed to two items per list and to the fields that carry no Russian prose: `limits` and the explanatory strings are counted in the footer below instead of being quoted.


## Parameters

| Name | Type | Default |
|---|---|---|
| `path` | `str` | required |
| `start` | `int \| None` | `None` |
| `end` | `int \| None` | `None` |

## What it returns

Result keys visible in the code: `changed_since_index`, `path`, `requested`, `sha256_index`, `sha256_now`, `text`, `total_lines`.

The body also writes these fields into the answer envelope itself (`extra`): `extract_kind`, `extract_note`, `in_index`, `suggest`, `total_lines`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `util.decode_text`, `util.sha256_bytes`, `util.to_posix` |
| Guarded by | the index revision is read (`current_rev`), so every fact belongs to a named revision |
| Writes | `extract_kind`, `extract_note`, `in_index`, `suggest`, `total_lines` into the answer envelope |
| Empty answer | yes, and names where to go instead: `repo_map` |

```mermaid
flowchart TD
  Start[query live_read]
  Rev{index revision}
  NoIndex[refused: no index]
  Call0[util.decode_text]
  Call1[util.sha256_bytes]
  Call2[util.to_posix]
  Found{found}
  Empty[empty result + suggest: repo_map]
  Out[envelope with result]
  Start --> Rev
  Rev -- none --> NoIndex
  Rev -- rev-N --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `live_read`.

## Around this group

← previous in the group: [`code`](op-code)

→ next in the group: [`neighbors`](op-neighbors)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_live_read` in `src/ragraf/facade.py:6760` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_live_read`, `src/ragraf/facade.py:6760`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
