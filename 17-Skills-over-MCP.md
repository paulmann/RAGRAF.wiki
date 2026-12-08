# 17 · Skills over MCP and skill exchange

> Release 0.16.0. Standard: MCP extension `io.modelcontextprotocol/skills` (SEP-2640).

RAGRAF serves **agent skills** as MCP resources and can move a whole set of skills —
with the agent profile and its instructions — into another harness. Both halves exist
because a tool description says *what* a server can do, while a skill says *how* to do
the work, and because "copy the folder" is not a transfer: it loses files, formats and
provenance without a single error.

---

## 1. What the server exposes

`initialize` declares the extension next to `resources` (without `resources` the
declaration is void):

```json
"capabilities": {
  "resources": { "subscribe": false, "listChanged": false },
  "extensions": { "io.modelcontextprotocol/skills": { "directoryRead": true } }
}
```

`serverInfo.skills` and `serverInfo.skillSources` carry the counts and source names, so
"why does the model not see the skill" is answered before the first call.

| Method | What it returns |
|---|---|
| `skills/list` | every publishable skill: URI, verbatim frontmatter, **complete** `resources[]` with `sha256` and size; paged, one skill never split |
| `skills/get` | one skill by URI, including one a partial listing omitted; unknown URI → `-32602` |
| `resources/read` | a file by `skill://<source>/<name>/SKILL.md`; reading does **not** activate the skill |
| `resources/directory/read` | direct children of a skill directory (`inode/directory` for subdirectories) |

URI shape: `skill://<source>/<name>/SKILL.md`. The last segment equals `name` from the
frontmatter, the source is the registry namespace (`corpus`, `autoclaw`,
`deepseek-harness`, `multitool`, `claude-code`, `dir`). Two sources with one skill name
give **two** URIs — a name is a label, the URI is the identity.

Limits and refusals: **512 files / 16 MiB** per skill, checked from the manifest before
any read. A skill without a valid name, with a directory/frontmatter mismatch, without a
description or over the limits is **not published** over `skill://`; it stays in the
registry with a reason (`bad_name`, `name_mismatch`, `no_description`,
`limits_exceeded`) and can still be transferred as files.

---

## 2. Where skills come from

One place — `integrations/index.json`, the same file that describes client
configuration:

```json
"skills": {
  "native": "skill-md",
  "roots": { "global": ["~/.config/gigatool/skills"], "project": [".opencode/skills"] },
  "config": { "path": "~/.config/gigatool/opencode.json", "key": "skills",
              "format": "json-object" },
  "restart_required": true,
  "measured_at": "2026-12-09"
}
```

`ragraf_skill_sources` prints the roots, how many skills each holds, which are
publishable, and **why** a source is empty (`no_dir`, `empty`, skipped directories).
A second list in code is forbidden: it would diverge silently and a skill would stop
being manageable from the interface.

---

## 3. Moving a set into another harness

### 3.1 Export

```text
ragraf_skill_export(bundle="harness-ru", source="autoclaw",
                    agent_id="harness-ru", agent_name="Project HARNESS.RU",
                    http_catalog=True)
```

The bundle contains `bundle.json` (manifest), `skills/<name>/...` byte for byte,
`AGENTS.md`, `AGENT.md`, `agent.json`, `REPORT.md`. The manifest lists every file with
`sha256` and size, plus a **content digest** computed without dates and without machine
paths: two exports of the same set produce the same digest.

The bundle is written to `.ragraf/exchange/` by default. Anywhere else inside the
corpus it would change the corpus hash and trigger a full rebuild — the operation
refuses with `corpus_unsafe` instead.

Text files are scanned against the secret vault: a hit stops the export with the record
name and the path, never the value.

### 3.2 Import

```text
ragraf_skill_import(bundle=".ragraf/exchange/harness-ru", to="multitool", dry_run=True)
ragraf_skill_import(bundle=".ragraf/exchange/harness-ru", to="multitool", dry_run=False)
```

The plan is a list of writes with the final content already computed, so `dry_run`
shows exactly what will be written. On apply:

- skills go into the client's own directory (AutoClaw, DSH) or the bundle path is
  registered in the client's config (opencode/MultiTool) — one copy, updates visible;
- only declared keys are touched: `skills`, `instructions`; foreign keys
  (`permission`, `mcp`, model) stay as they were;
- each changed file gets a `*.bak-YYYYMMDD-HHMMSS` copy, writes are atomic;
- the agent file form is chosen from the **target build's** `config-schema.json`:
  `agent` with a closed ID list (V1) or `agents` with an open map (V2). A guess here
  produces a config the build silently ignores.

Conflict policy `skip | overwrite | keep-both` (default `skip`). Rollback:

```text
ragraf_skill_import(bundle="...", to="multitool", ...)  # returns operation_id
ragraf_skill_verify(bundle=".ragraf/exchange/harness-ru")
```

A tampered bundle fails `skill_verify` (digest or size mismatch) and **import refuses
before writing anything**.

### 3.3 Signing (Enterprise)

```text
ragraf_skill_sign(bundle=".ragraf/exchange/harness-ru")
```

Ed25519 over the canonical manifest (`src/ragraf/signing.py`). The signature lives in
the manifest; `skill_verify` reports three states: not signed, signature matches,
signature does not match. No key → `signing_unavailable`, never "signed" without a
signature. A signature covers the manifest, not the files: file corruption is caught by
size/hash verification, which is what blocks the import.

---

## 4. HTTP catalog

For clients that read skills by URL (`skills.urls` in MultiTool), `--http-catalog`
writes a static catalog next to the bundle:

- opencode form — `<base>/index.json` with `{"skills":[{"name","version","files":[]}]}`
  and files at `<base>/<name>/<file>`; `version` is a content label;
- discovery form — `/.well-known/agent-skills/index.json` with `$schema`, `type`,
  `url`, `digest` (0.2.0).

Plain files: serve them with any local server. No token and no extra port in the
product, because the admin panel's authentication must not be weakened for a foreign
client.

---

## 5. Editions

| Capability | Edition | Adds |
|---|---|---|
| `skills-mcp` | Community | `skill://`, `skills/list`, `skills/get`, manifest with hashes |
| `skills-catalog` | Pro | paginated body reading, reference files, instruction budget |
| `skill-exchange` | Pro | bundle export/import, plan, rollback, integrity verification |
| `skill-attestation` | Enterprise | Ed25519 signature of a bundle |

Standard transport of your own skills is compatibility, not merchandise; the paid part
is moving an agent between harnesses; the closed part is signature and installation
binding.

---

## 6. Boundaries

- RAGRAF **never executes** skill files — not at export, not at read.
- **No archives**: a second delivery form would bypass the checks (the standard removed
  archives for the same reason).
- `allowed-tools` from frontmatter is read and **not applied**; permissions belong to
  the owner of the target agent.
- Memory and secrets are **not** transferred with skills.
- The skill text is not rewritten: bytes travel as they are, otherwise hashes and the
  host's approval stop meaning anything.
- A signature proves integrity and the signing key, not the reputation of the source.

---

## 7. Quick recipe: AutoClaw → MultiTool

1. `ragraf_skill_sources` — see the AutoClaw root and the skill names.
2. `ragraf_skill_export(bundle="harness-ru", source="autoclaw", agent_name="…")`.
3. `ragraf_skill_verify(bundle=".ragraf/exchange/harness-ru")` — 0 problems.
4. `ragraf_skill_import(..., to="multitool", dry_run=True)` — read the plan.
5. `ragraf_skill_import(..., dry_run=False)` — writes 2 files (config + agent file).
6. Restart MultiTool: the configuration is read at start-up. The new agent appears as
   `agent/<id>.md`; skills are registered through `skills.paths`.

Measured 09.12.2026: bundle of 14 skills / 81 files / 641 000 bytes, verified by 81
hashes, imported into MultiTool with `written: 2`, `errors: []`, and a backup next to
`opencode.json`.

---

## 8. Where to read more

- Layer document: `docs/03_implementation/SKILLS-OVER-MCP.md` in the repository.
- Contract tests: `tests/test_skill_pack.py`, `test_skill_mcp.py`,
  `test_skill_exchange.py`, `test_skill_http.py`, `test_skill_sign.py`.
- Standard: SEP-2640 *Skills Extension* (Final).
