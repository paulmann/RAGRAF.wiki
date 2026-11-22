# sso_map_roles

Mapping groups of the external directory onto panel roles.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `sso` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_sso_map_roles` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query sso_map_roles …` |

## Why it exists

The operation needs no network: it answers which rights a group will give BEFORE the login is switched on. Without it the mapping would be tested by an attempt to log in — that is, blind — and a mistake in the configuration would look like "the provider did not let us in". An empty list of groups is not an error: the answer returns the mapping and the reason why no rights follow (by default no right is granted).

## What it solves

- Check what a group of the external directory will be allowed to do.
- Prepare the mapping before switching the login on.
- Read an empty group list as a stated outcome, not as a failure.

## How to use it

Command line: `ragraf -p <config> query sso_map_roles`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query sso_map_roles
```

The same call through MCP: `ragraf_sso_map_roles()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `groups` | `list[str] \| None` | `None` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `note`, `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `sso_mod.config_from_settings`, `sso_mod.map_roles`, `sso_mod.problems` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `note`, `suggest` into the answer envelope |
| Empty answer | yes, and names where to go instead: `edition`, `sso_login` |

```mermaid
flowchart TD
  Start[query sso_map_roles]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[sso_mod.config_from_settings]
  Call1[sso_mod.map_roles]
  Call2[sso_mod.problems]
  Found{found}
  Empty[empty result + suggest: edition sso_login]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Call2
  Call2 --> Found
  Found -- no --> Empty
  Found -- yes --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `sso_map_roles`.

## Around this group

← previous in the group: [`sso_login`](op-sso_login)

→ next in the group: [`siem_export`](op-siem_export)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_sso_map_roles` in `src/ragraf/facade.py:8917` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_sso_map_roles`, `src/ragraf/facade.py:8917`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
