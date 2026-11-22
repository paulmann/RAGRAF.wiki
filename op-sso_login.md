# sso_login

OIDC sign-in: exchanging the authorisation code and verifying the id_token.

| | |
|---|---|
| **Group** | [External contours](04-Operations-Reference#external-contours) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `sso` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_sso_login` · may change state · can reach outside the machine |
| **CLI** | `ragraf -p <config> query sso_login …` |

## Why it exists

The login exchanges an authorization code and verifies the `id_token`: the signature against the provider's JWKS, then the claims `iss`, `aud`, `exp`, `nonce` and the presence of `sub`. Roles are taken ONLY from the mapped groups in `sso_group_roles`; a role claim placed directly in the token is not read, because otherwise rights would arrive from the client.

## What it solves

- Complete an OIDC login with a verified token.
- Take roles from the configured group mapping rather than from the token.
- Be refused before any work when the enterprise licence is not valid: the edition gate refuses first, and the refusal is named in `refused`.

## How to use it

Command line: `ragraf -p <config> query sso_login`. The flags follow the parameter names; the CLI maps a few of them to its own switches, listed in [05 · CLI Reference](05-CLI-Reference).

```
$ ragraf -p <config> query sso_login
```

The same call through MCP: `ragraf_sso_login()`.

**No executed example.** This operation needs the enterprise edition, and the demo run is a community one.

The call form above is generated from the signature; running it needs a corpus that supports the operation, and the page does not pretend an answer it has not seen.


## Parameters

| Name | Type | Default |
|---|---|---|
| `code` | `str` | `''` |
| `state` | `str` | `''` |
| `provider` | `str` | `''` |
| `redirect_uri` | `str` | `''` |

## What it returns

`result` is assembled at runtime, so the code carries no static list of its keys: the shape is whatever the sentence above describes, and the diagram below shows the steps that build it.

The body also writes these fields into the answer envelope itself (`extra`): `suggest`.

The envelope around the result is the same for every operation; how to read it: [04 · Operations reference](04-Operations-Reference#how-to-read-an-answer).

## How it works

| Step | What happens |
|---|---|
| Reads | none of the three stores directly — the answer comes through the engine the body calls, or from what the call is given |
| Calls | `sso_mod.config_from_settings`, `sso_mod.login` |
| Guarded by | the capability gate (`_feature_module`) first, so an edition without the capability is refused before any work |
| Writes | `suggest` into the answer envelope |
| Empty answer | no separate branch: the body returns what it computed |

```mermaid
flowchart TD
  Start[query sso_login]
  Gate{capability gate}
  Refused[refused: the edition names the requirement]
  Call0[sso_mod.config_from_settings]
  Call1[sso_mod.login]
  Out[envelope with result]
  Start --> Gate
  Gate -- closed --> Refused
  Gate --> Call0
  Call0 --> Call1
  Call1 --> Out
```

## Where it stops

Every answer carries a `limits` field, and it is never empty when a boundary exists: that is where the limits of this particular call are named — which part of the corpus was not covered, which fact could not be confirmed, what the operation refused to guess.

The boundary of the whole **External contours** group is stated once, on the [reference page](04-Operations-Reference#external-contours). It is a sentence about the group, so it is not repeated here as if it were a sentence about `sso_login`.

## Around this group

← previous in the group: [`broker_rotate`](op-broker_rotate)

→ next in the group: [`sso_map_roles`](op-sso_map_roles)

[The full table with all 87 operations](04-Operations-Reference) · [A–Z index](Operations-Index) · [External contours](04-Operations-Reference#external-contours)

---

*Where these fields come from: the parameters, their types and defaults are read from the signature `op_sso_login` in `src/ragraf/facade.py:8850` (line numbers as of 0.12.0); the MCP annotations from the tool registration; the edition from `src/ragraf/edition_baseline.json`; the guards, calls, stores, envelope fields and the diagram from the body of that same method. The example is a run of `tools/build-op-examples.py` on the demo corpus at revision rev-0002; fields whose value is Russian prose in this build (`limits`, explanatory strings) are counted, not quoted. Nothing else on this page is written by hand.*

*The reason and the tasks above are a translation of the docstring of `op_sso_login`, `src/ragraf/facade.py:8850`, kept in `tools/op-text.json` next to the line it came from. That file is the only hand-written text in the pipeline; the gate `tools/check-op-text.py` checks that the line exists and that its text is English.*
