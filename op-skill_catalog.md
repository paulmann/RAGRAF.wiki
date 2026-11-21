# skill_catalog

Which skills the corpus carries and what reading each one costs, before any body is read.

| | |
|---|---|
| **Group** | [Navigation and reading](04-Operations-Reference#navigation-and-reading) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `skills-catalog` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_skill_catalog` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query skill_catalog …` |

## Why it exists

Instructions cost context, and until this operation existed an agent learned the price of a skill only after reading it. The catalog names the price before the read: `body_bytes` per skill and `budget_left` in the answer, so the choice between «read the body» and «read the reference» is made with numbers.

## What it solves

- See which skills the corpus carries, with a one-line description of each.
- Decide what to read using `body_bytes` and `budget_left`, not after the fact.
- Name a skill without reading anything, to pass it on to `skill_load`.

## How to use it

Command line: `ragraf -p <config> query skill_catalog`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query skill_catalog
```

The same call through MCP: `ragraf_skill_catalog()`.

**No executed example.** This operation needs the pro edition, and the demo run is a community one; the form is exact, the answer is not shown.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

This operation takes no parameters.

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `budget_left`, `budget_total`, `budget_used`, `note`, `source`, `total`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `skills_mod.SkillCatalog` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `budget_left`, `budget_total`, `budget_used`, `note`, `source`, `total` into the answer envelope |
| Empty answer | yes |

```mermaid
flowchart TD
  Start[query skill_catalog]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[skills_mod.SkillCatalog]
  Found{found}
  Empty[empty result]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **Navigation and reading** group is stated once, on the [reference page](04-Operations-Reference#navigation-and-reading). It is a sentence about the group, so it is not repeated here as if it were a sentence about `skill_catalog`.

## Around this group

← previous in the group: [`catalog`](op-catalog)

→ next in the group: [`skill_load`](op-skill_load)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [Navigation and reading](04-Operations-Reference#navigation-and-reading)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_skill_catalog` in `src/ragraf/facade.py:5579` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_skill_catalog`, `src/ragraf/facade.py:5579`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
