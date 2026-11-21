# CLI Reference

*Exact surface of `ragraf` (console command after `pip install -e .`, or `python tools/ragraf.py`, or `scripts/ragraf.ps1`). Re-measured 2026-11-10 against `src/ragraf/cli.py`: **26 subcommands**, **82 `query` operation names**, version **0.10.0** plus unreleased changes.*

---

## Invocation & global rules

```
ragraf [--project <cfg>] [--json] <command> [command args]
```

| Rule | Detail |
|---|---|
| **Global flags go BEFORE the subcommand** | `ragraf -p cfg --json query search "x"` ✔ · `ragraf query search "x" -p cfg` ✘ |
| **Exception: `ensure` has its own `--json`** | `ragraf ensure <dir> --json` (after the subcommand) |
| `--project/-p` | path to the corpus config. Not required for `init`, `catalog`, `ensure` (they resolve/create it); required elsewhere — a clear hint is printed instead of a traceback when missing |
| `--json` | machine-readable output (the envelope, unchanged) |
| `--version` | `ragraf 0.10.0` |

A subcommand that declares its own `--json` accepts it after the name as well (`edges`, `feedback`, `analytics`, `db`, `locks`, `sources`, `map`, `route`, `secrets`). Those that do not — `query`, `status`, `catalog`, `usage`, `compact`, `server`, `edition`, `docgraph` — only see the global flag, so it must stand before the subcommand.

### Exit codes (contract)

| Code | Meaning |
|---|---|
| **0** | success — **including «not found»** (`found=false` in the payload) |
| **1** | runtime error |
| **2** | usage error (bad args, missing config) |
| **3** | **layer refusal** — the operation cannot run right now (e.g. `slice` at `capability≠full`). Not «empty result», not «broken tool» |

*(The constant `EXIT_NOT_FOUND` remains as an alias of 3 for old external callers; its meaning is «layer refused» — `src/ragraf/cli.py:36`.)*

### Subcommands at a glance

Short descriptions are the root parser's own (`ragraf --help`), translated; the flag tables further down come from each subcommand's `--help`.

| Subcommand | Purpose |
|---|---|
| `init` | create a corpus config for a new project |
| `ensure` | find the corpus by project directory, bring it up to date or create it |
| `register` | register the development in the registry |
| `index` | full indexing of the corpus |
| `reindex` | reindex + archive the drift ledger |
| `check` | verify the checksum and reindex on changes |
| `drift` | find differences between index and code (the index is unchanged) |
| `status` | index state |
| `drop` | delete the current revision's data (history preserved) |
| `selftest` | environment self-check |
| `catalog` | the registry of developments: what is indexed, with which checksums |
| `query` | facade operations (fixed set of 82 names) |
| `edges` | a symbol's edges: directions and evidence kind |
| `locks` | indexing and registry locks: who holds them, what was abandoned |
| `server` | live MCP servers: status and restart after a code change |
| `compact` | retention policy: volume, rotation tail, VACUUM |
| `db` | collect live database structure and row samples |
| `docgraph` | document graph: layer state and run plan |
| `map` | metadata map of the allowed roots |
| `route` | where to go for an answer: the map and local indexes |
| `sources` | allowed roots for the metadata map |
| `usage` | call statistics and effect estimate |
| `feedback` | local usefulness report (no network) |
| `analytics` | export and delete local analytics |
| `edition` | which edition is in effect, what it allows and what proves it |
| `secrets` | secret vault: values, agent rights, audit |

---

## Corpus lifecycle

### `init <root>` — create a corpus config
The **only** command that works without `--project` (it creates one). Inspects the directory and derives languages, includes, excludes, thresholds. Prints the config path.

```
ragraf init ./myproject [--name <effort>] [--config <path>] [--force]
```

| Flag | Meaning |
|---|---|
| `--name` | registry category (default: directory name) |
| `--config` | where to write the config (default: `config/`) |
| `--force` | overwrite an existing config |

> After `init`, review `include`/`exclude` — especially secret-bearing paths (`config.local.*`, `.env`, keys). Then: `register` + `index`, or just `ensure`.

### `ensure [<root>] [--json] [--no-create] [--no-index] [--force]`
One-call readiness: **find** the corpus by project directory → **rebuild** if stale → **create** if unknown. Root defaults to `.`.

| Flag | Meaning |
|---|---|
| `--no-create` | do not create a corpus for an unknown directory |
| `--no-index` | check state only, do not index |
| `--force` | bypass the freshness cache |
| `--json` | machine-readable outcome: `status ∈ actual·reindexed·created·not_a_project·error`, `config`, `rev_id`, `files`, `reason`, `notes[]`, `seconds` |

`not_a_project` is a deliberate guard (no `.git`/manifests — a home directory or drive root never becomes a corpus), **not** an environment error.

### `register [--category <name>]`
Register the development effort in the machine registry (`catalog/catalog.json`).

### `index [--no-vectors] [--limit-files N]`
Full indexing → new `rev-NNNN`. `--no-vectors`: skip the embedding layer (no model download; lexical search works). `--limit-files`: pilot revisions (P7). With `--json` prints `{rev_id, ok, files, seconds, …}`. Records the run in the registry.

### `reindex [--no-vectors] [--limit-files N]`
New snapshot + **archives the drift ledger** into `drift/archive/<from>_to_<to>.md` (three mandatory sections: corpus changes · re-verified knowledge · changed slice borders). History rows are never deleted.

### `check [--category <name>] [--no-reindex]`
Compare `corpus_hash` against the revision; reindex if changed (unless `--no-reindex`).

### `drift [--scan] [--detected-by K] [--note TEXT]`
Register differences **without touching the index**. `--scan` = full sha256+symbol comparison; `--detected-by ∈ hook:session-start · compare (default) · git-diff · db-schema-diff · manual`.

### `status`
No flags of its own. Revision, coverage, capability (+reason), stage timings, ledger size, compute state. The machine-readable envelope comes from the global `--json` (before the subcommand).

### `drop`
Delete the current revision's data (**history is preserved**). With `index` afterwards — the reproducibility check (NFR-6).

### `selftest`
Environment report: `python`, `tree_sitter`, `php_grammar`, `sqlite_vec`, `fastembed`, `tiktoken`, `fts5`, `vec0_loadable`, `embedding_model` (required) + `joern`, `java` (optional). The global `--json` gives `{checks:[{check, ok, detail}], versions, all_ok}`.
> **Always exits 0.** It is a report, not a gate — a «green selftest» proves nothing by itself; read the checks.

### `catalog`
The registry: per effort — revision, checksum, `hash_matches`, counts, run history. No flags of its own; the installer parses the text.

### `usage [--agent A] [--agent-kind K] [--task T] [--reset]`
Call telemetry and effect estimate.

| Flag | Meaning |
|---|---|
| `--agent` | only this agent (e.g. `AutoClaw`) |
| `--agent-kind` | only this family: `autoclaw · external · internal` |
| `--task` | only this task (the `RAGRAF_TASK` label — statistics for ONE task across processes) |
| `--reset` | clear the call journal for a clean before/after measurement |

---

## Answering questions

### `query <op>` — 82 operation names

```
ragraf -p <cfg> [--json] query <op> [text] [flags]
```

**The 87 and the 82.** The facade holds 87 operations (`op_*` methods in `src/ragraf/facade.py`); the `query` subcommand accepts 82 names — the list `OPS` in `src/ragraf/cli.py`, which the parser binds through `choices=OPS`. The two counts are not one nested in the other, and the help output does not show the difference; only the source does:

- six facade methods have no `query` name: `compact` (it is a subcommand of its own) and five operations of closed layers — `shared_index_status`, `shared_index_publish`, `shared_index_query`, `broker_issue`, `broker_rotate` (`src/ragraf/facade.py:3311`, `:9391`, `:9416`, `:9456`, `:9573`, `:9631`). The broker pair is reachable as MCP tools (`ragraf_broker_issue`, `ragraf_broker_rotate`, `src/ragraf/mcp_server.py:551`); the shared-index three have neither a `query` name nor an MCP tool in this build and answer with a refusal that names the missing module;
- one `query` name has no `op_*` method: `usage` is dispatched by the CLI directly (`src/ragraf/cli.py:950`) to `usage_summary` (`src/ragraf/facade.py:2420`).

Grouping below is ours; the names are exactly the ones the parser accepts.

Each name below links to its own page, where the parameters and the boundaries of that operation are written out; the alphabetical list is on [Operations A–Z](Operations-Index).

| Group | Names |
|---|---|
| Navigation | [`search`](op-search) · [`search_multi`](op-search_multi) · [`symbol`](op-symbol) · [`references`](op-references) · [`callers`](op-callers) · [`callees`](op-callees) · [`impact`](op-impact) · [`slice`](op-slice) · [`edge_evidence`](op-edge_evidence) · [`neighbors`](op-neighbors) · [`route`](op-route) |
| Code and structure | [`code`](op-code) · [`live_read`](op-live_read) · [`repo_map`](op-repo_map) · [`schema`](op-schema) · [`table_usage`](op-table_usage) · [`routes`](op-routes) · [`duplicates`](op-duplicates) · [`entrypoints`](op-entrypoints) · [`dead_code`](op-dead_code) · [`class_usage`](op-class_usage) · [`policy_trace`](op-policy_trace) · [`write_check`](op-write_check) · [`excludes`](op-excludes) |
| Index state | [`index_status`](op-index_status) · [`freshness`](op-freshness) · [`catalog`](op-catalog) · `usage` · [`calibrate`](op-calibrate) · [`preflight`](op-preflight) · [`gate`](op-gate) · [`task_stats`](op-task_stats) · [`task_set`](op-task_set) |
| Drift and memory | [`drift_report`](op-drift_report) · [`drift_ack`](op-drift_ack) · [`diff`](op-diff) · [`note`](op-note) · [`notes`](op-notes) |
| Live databases | [`db_schema`](op-db_schema) · [`db_table`](op-db_table) · [`db_relations`](op-db_relations) · [`db_sample`](op-db_sample) · [`db_drift`](op-db_drift) · [`db_cross`](op-db_cross) · [`contract_drift`](op-contract_drift) |
| Documents | [`doc_search`](op-doc_search) · [`doc_search_levels`](op-doc_search_levels) · [`doc_get`](op-doc_get) · [`doc_status`](op-doc_status) · [`doc_validate`](op-doc_validate) · [`doc_ocr`](op-doc_ocr) · [`doc_asof`](op-doc_asof) |
| Provenance | [`dependents`](op-dependents) · [`stale_cascade`](op-stale_cascade) |
| Document graph | [`entity_neighbors`](op-entity_neighbors) · [`doc_relations`](op-doc_relations) · [`themes`](op-themes) · [`global_overview`](op-global_overview) |
| Quality loop | [`quality_suite`](op-quality_suite) · [`quality_diff`](op-quality_diff) · [`quality_pair`](op-quality_pair) · [`quality_trace`](op-quality_trace) · [`quality_prune`](op-quality_prune) |
| Contract pins | [`contract_pin_status`](op-contract_pin_status) · [`contract_pin_approve`](op-contract_pin_approve) |
| External access | [`sso_login`](op-sso_login) · [`sso_map_roles`](op-sso_map_roles) · [`siem_export`](op-siem_export) · [`siem_test`](op-siem_test) |
| Closed loop | [`license_offline`](op-license_offline) · [`attest_bundle`](op-attest_bundle) |

The flags below are the `query` parser's full set, split by what they do. In the **Ops** column, `—` means the help does not tie the flag to a particular operation: the parser accepts the flag for `query` as a whole, and each operation then validates its own subset — a wrong `--mode` for the operation is a usage error, not a silent substitution.

#### Addressing

| Flag | Ops | Meaning |
|---|---|---|
| `text` (positional) | — | primary argument: query text, table, symbol or document, as the operation expects |
| `--name` / `--fqn` / `--target` | — | symbol addressing |
| `--path` | — | file filter / target file |
| `--table` | — | table target |
| `--doc` | doc_status, doc_validate | document (path or doc_id) |
| `--locator` | doc_get | chunk address (`path:12`, `path#anchor`, …) |
| `--scope` | — | what to map |
| `--depth N` | — | graph depth |
| `--direction back·forward` | — | slice direction |
| `--style compact·signatures` | — | body style |
| `--detail normal·deep` | — | map detail |
| `--budget N` | repo_map | token budget |
| `--include-containers` | — | return nested spans (a container class comes back as its header) |
| `--kind` | search: `file·symbol·table·route·doc` · edge_evidence: `calls·calls_heuristic·…·all` | what to look for |
| `--mode` | — | the parser accepts the union `full·hard·all·auto·code·docs·themes·local·global·both·read·write·missing·unused·request·issue·accept·transfer`; each operation takes a subset |

#### Provenance, confidence, sources

| Flag | Ops | Meaning |
|---|---|---|
| `--hard` | — | proven links only |
| `--min-confidence X` | — | confidence threshold 0..1 (default 0.5; proven links are never cut) |
| `--no-verify` | route | do not compare the fingerprint of the recommended corpus |
| `--source auto·index·disk` | — | where the text comes from (default: index) |
| `--asof <date>` | doc_search, doc_get, entity_neighbors, doc_relations | edition as of a date (`YYYY-MM-DD` or `DD.MM.YYYY`) |
| `--include-superseded` | doc_search | show replaced editions |
| `--no-stated` | dependents | derived conclusions only, without human statements |

#### Search output

| Flag | Ops | Meaning |
|---|---|---|
| `--limit N` | — | result cap |
| `--with-text` | search | attach a fragment of indexed text to each hit |
| `--text-width N` | search | fragment length in characters (with `--with-text`) |
| `--queries "a\|b"` | search_multi | several queries in one call |
| `--regex` | search_multi | treat the queries as regular expressions |
| `--per-corpus N` | neighbors | how many hits to take from each neighbour |
| `--stack php,sql` | neighbors | stack instead of the measured one |
| `--min-shared N` | neighbors | how many shared languages count as neighbourhood |
| `--no-text` | neighbors | do not attach text fragments |

#### Drift, notes, tasks

| Flag | Ops | Meaning |
|---|---|---|
| `--since N` | — | ledger entries after this id |
| `--since-rev <rev>` | diff | revision to compare from (default: the previous one) |
| `--note TEXT` | — | note text |
| `--tags "a,b"` | note | labels |
| `--task <label>` | note, notes | task label |
| `--entry-ids "id1,id2"` | — | node/chunk identifiers |
| `--fact <id>` | dependents | the fact whose dependents are wanted |
| `--changed "…"` | stale_cascade | what changed: facts or addresses, comma-separated |
| `--apply` | stale_cascade | set the marks (default is a report only) |
| `--clear-marks` | stale_cascade | close the marks after a recompute |
| `--format markdown·json` | task_stats | report kind |
| `--clear` | task_set | remove the task label |

#### Documents and contracts

| Flag | Ops | Meaning |
|---|---|---|
| `--manifest <path>` | contract_drift | YAML manifest of intent (default `contracts.yaml` in the corpus root) |
| `--declared-source manifest·anchors·both` | contract_drift | where intent comes from — the manifest, comment anchors, or both (the manifest wins) |
| `--date <date>` | doc_asof | effective date (`YYYY-MM-DD` or `DD.MM.YYYY`) |

#### Before a write

| Flag | Ops | Meaning |
|---|---|---|
| `--columns "A,B,C"` | write_check | the column list to check |
| `--values N` | write_check | how many values the statement has |
| `--operation insert·update·delete` | write_check | kind of write |

#### Preflight and the quality loop

| Flag | Ops | Meaning |
|---|---|---|
| `--root <dir>` | preflight | directory to inspect (default: the corpus root) |
| `--sample N` | preflight | how many files to parse for the timing measurement |
| `--label <text>` | quality_suite | run label |
| `--no-record` | quality_suite | measure but do not record the run |
| `--session <id>` | quality_suite, quality_trace | whose behaviour cases are being checked |
| `--trace-action save·list·replay` | quality_trace | what to do with a failure trace |
| `--case-id <id>` | quality_trace | the case whose failure is recorded |
| `--trace-id <id>` | quality_trace | the trace to replay |
| `--from-run N` / `--to-run N` | quality_diff, quality_pair | comparison window |
| `--keep N` | quality_prune | how many recent runs to keep (default: the journal limit) |
| `--dry-run` | quality_prune, siem_export | list only (default for `quality_prune`); for `siem_export`: build the set, do not send |
| `--no-dry-run` + `--confirm` | quality_prune | actually delete (both are required) |

#### External access, licence, attestation

| Flag | Ops | Meaning |
|---|---|---|
| `--code`, `--state`, `--provider`, `--redirect-uri` | sso_login | authorization code, state of the attempt, provider kind, return address |
| `--groups "a,b"` | sso_map_roles | groups to map |
| `--source-kind access·secrets·all` | siem_export | which journal to export |
| `--request <file>`, `--out <path>`, `--edition <name>`, `--licensee <name>`, `--days N`, `--public-key <b64>` | license_offline | offline licence request and where to put it |
| `--attest-verify`, `--bundle <dir>`, `--tree <dir>`, `--with-sbom`, `--no-editions`, `--gate-report <file>`, `--no-sign` | attest_bundle | verify an existing bundle instead of building one; what to include |
| `--op-name <op>`, `--all-ops`, `--approved-by <who>`, `--pin-note <text>` | contract_pin_approve | which operations to pin, by whom, with a note |

`--pin-note` is deliberately named differently from the `--note` of other operations — check the operation before reusing a command line.

#### Gate, freshness, answers

| Flag | Ops | Meaning |
|---|---|---|
| `--payload <json>` | gate | the call to judge (file, `-` for stdin, or a literal string) |
| `--gate-mode warn·ask·deny·off` | gate | decision mode (default from `RAGRAF_GATE_MODE`, else `ask`) |
| `--hook` | gate | answer in the DSH hook format (JSON on stdout, refusal as code 2) |
| `--force` | freshness | check past the cache |
| `--answer` | — | also return a formulated answer with references |

#### Examples

```bash
# navigation
ragraf -p cfg query symbol --name CorpusScanner
ragraf -p cfg query callers --fqn "App\Core\Config::get" --depth 2 --hard
ragraf -p cfg query search "reindex threshold" --with-text --limit 10

# before an edit
ragraf -p cfg query impact --target "OrderService::submit" --mode hard --depth 3
ragraf -p cfg query write_check orders --columns "No,Status,OwnerID" --operation insert

# permissions & presentation
ragraf -p cfg query policy_trace can_act --action mark_paid
ragraf -p cfg query class_usage auth-card --mode missing

# freshness & meta
ragraf -p cfg query freshness --force
ragraf --json -p cfg query index_status
```

### `edges [--fqn FQN] [--name NAME] [--kind KIND] [--evidence] [--limit LIMIT] [--json]`
The subcommand form of `edge_evidence`: a symbol's edges with their direction and proof.

| Flag | Meaning |
|---|---|
| `--fqn` | the symbol (or use `--name`) |
| `--name` | symbol by name |
| `--kind` | edge kind (`calls`, `calls_heuristic`, …, `all`); by default only call edges |
| `--evidence` | print the evidence kind and coordinate at each edge |
| `--limit` | result cap |
| `--json` | machine-readable output |

---

## Operations and hygiene

### `locks [--clear] [--force] [--reason REASON] [--older-than SECONDS] [--json]`
Indexing and registry locks: who holds them, what was abandoned.

| Flag | Meaning |
|---|---|
| `--clear` | remove abandoned locks (holder is dead, or the lock cannot be read) |
| `--force` | also remove locks whose process is alive but silent — requires `--reason` |
| `--reason` | the reason for a forced removal |
| `--older-than` | silence threshold in seconds for `--force` (default: any) |
| `--json` | machine-readable output |

### `server {status,restart}`
Live MCP servers. `status`: which servers are alive, their build fingerprint, divergence from disk. `restart`: end the servers — the client raises them again on the new code. No `--json` of its own.

### `compact [--plan] [--apply] [--yes] [--vacuum] [--no-vacuum] [--retain N]`
Retention policy: how much is stored, how long the rotation tail is, whether to VACUUM. No `--json` of its own.

| Flag | Meaning |
|---|---|
| `--plan` | numbers only, change nothing (default behaviour) |
| `--apply` | perform the cleanup; requires `--yes` |
| `--yes` | confirmation of the irreversible cleanup |
| `--vacuum` | run VACUUM regardless of the free-page threshold |
| `--no-vacuum` | do not VACUUM even above the threshold |
| `--retain` | how many recent revisions to keep (default: the `retain_revs` setting) |

### `db [--probe-only] [--dialect {mysql,postgresql}] [--enabled] [--no-enabled] [--samples] [--no-samples] [--json]`
Collect the structure of live databases and sample rows.

| Flag | Meaning |
|---|---|
| `--probe-only` | check the connection only, collect nothing |
| `--dialect` | override the dialect from the settings |
| `--enabled` / `--no-enabled` | turn collection on / off for this run |
| `--samples` / `--no-samples` | collect row samples or not (default: as in the settings) |
| `--json` | machine-readable output |

### `docgraph {status,build,themes}`
Document graph. `status`: what is configured and what is built. `build`: the extraction run (stage 2). `themes`: build the layer's themes (free, no model). No `--json` of its own.

### `map {status,scan,find} [text] [--source SOURCE] [--max-files N] [--max-seconds N] [--limit N] [--json]`
Metadata map of the allowed roots — what is there before anything is indexed.

| Flag | Meaning |
|---|---|
| `text` (positional) | the query for `find` |
| `--source` | id or path of the source (for `scan`) |
| `--max-files` | cap on files per scan |
| `--max-seconds` | time cap per scan |
| `--limit` | result cap |
| `--json` | machine-readable output |

### `route [text] [--limit N] [--no-verify] [--json]`
Where to go for an answer: the metadata map and the local indexes.

| Flag | Meaning |
|---|---|
| `text` (positional) | what is being looked for |
| `--limit` | result cap |
| `--no-verify` | do not compare the fingerprint of the recommended corpus |
| `--json` | machine-readable output |

### `sources {list,add,remove,enable,disable,priority,secrets} [ident] [value] [--root ROOT] [--kind {project,folder,share}] [--priority N] [--note TEXT] [--network] [--source SOURCE] [--json]`
Allowed roots for the metadata map.

| Argument / flag | Meaning |
|---|---|
| `ident` (positional) | source id or path (for `remove`, `enable`, `disable`, `priority`) |
| `value` (positional) | the priority value |
| `--root` | directory path (for `add`) |
| `--kind` | `project · folder · share` |
| `--priority` | priority at which the root is ordered |
| `--note` | note about the root |
| `--network` | allow a network (UNC) root — without this flag such a path is rejected |
| `--source` | source id (for `secrets`) |
| `--json` | machine-readable output |

---

## Measurement and privacy

### `feedback [--days N] [--json]`
Local usefulness report. **No network** — the numbers never leave the machine.

### `analytics {export,delete} [--days N] [--out OUT] [--yes] [--json]`
Export or delete the local analytics journal.

| Flag | Meaning |
|---|---|
| `--days` | window of the export |
| `--out` | where to write the JSON (default: `catalog/analytics/`) |
| `--yes` | confirm deletion of the journal — a copy is always made |
| `--json` | machine-readable output |

---

## Licensing and secrets

Two unrelated subjects share one heading: which edition is in force, and the secret vault.

### `edition [--declared NAME] [--license FILE] [--baseline FILE] [--public-key KEY]`
Which edition applies, what it allows, and what proves it. No `--json` of its own — the global flag goes before the subcommand (`ragraf --json edition`).

| Flag | Meaning |
|---|---|
| `--declared` | check this declared edition instead of the one from the settings |
| `--license` | licence file (default `catalog/edition.license`) |
| `--baseline` | edition baseline file (default: the one in the package) |
| `--public-key` | trusted licence public key (base64); `-` trusts no key at all |

### `secrets {init,set,list,show,reveal,rm,grant,revoke,check,rotate,export,import,policy,audit} [name]`
The secret vault: values, agent rights, audit. Values never go into a file, a rule or a command line — read them into an environment variable for the lifetime of one command.

| Flag | Meaning |
|---|---|
| `name` (positional) | secret name |
| `--kind` | `password · token · api_key · private_key · certificate · connection_string · ssh_key · webhook · note · other` |
| `--service` | which service it belongs to |
| `--label` | human title |
| `--owner` | who is responsible for the value |
| `--note` | a note without the value |
| `--tags` | comma-separated labels |
| `--project` | corpus or project |
| `--visibility` | `all · listed · owner_only` — who can see the record |
| `--agents` | agent names, comma-separated (for `listed`) |
| `--expires` | deadline, e.g. `2027-01-31T00:00:00Z` |
| `--reason` | reason for issuing the value (audit) |
| `--captured` | stored as an encountered secret (requires capture to be switched on) |
| `--from-env` | take the value from an environment variable |
| `--from-file` | take the value from a file |
| `--passphrase-env` | variable holding the passphrase for `export`/`import` |
| `--out` | snapshot file for `export`/`import` |
| `--query` | search by name and metadata |
| `--tag` | filter by label |
| `--limit` | result cap |
| `--force` | overwrite the key |
| `--verify` | `audit`: recompute the journal's hash chain |
| `--export` | `audit`: dump the journal to a signed JSONL file |
| `--no-sign` | `audit --export`: leave the dump unsigned |
| `--json` | machine-readable output |

---

## Entry-point wrappers

| Entry | When | Notes |
|---|---|---|
| `ragraf` | after `pip install -e .` | console script → `ragraf.cli:main` |
| `python tools/ragraf.py …` | without install, or in scripts | adds `src/` to `sys.path`; removes `tools/` from `sys.path` so the file name never shadows the installed package (a real past defect, fixed & re-verified by the installer) |
| `scripts/ragraf.ps1 …` | pwsh sessions | resolves the interpreter: `-Python` → `~/.ragraf/venv` → `.venv` → PATH; enforces ≥3.13; sets `PYTHONPATH` (platform-correct separator) and `PYTHONIOENCODING=utf-8`, restores both on exit |
| `python tools/ragraf-mcp.py …` | MCP server (stdio) | see [MCP Integration](06-MCP-Integration) |
| `python tools/ragraf-admin.py …` | admin panel | see [Admin Panel](09-Admin-Panel) |

Environment variables: `RAGRAF_MODEL_CACHE` (model cache dir) · `RAGRAF_MODEL_CACHE_FORCE` (re-check cache) · `RAGRAF_DEBUG=1` (re-raise exceptions instead of exit codes) · `RAGRAF_TASK` (usage label) · `RAGRAF_JOERN_HOME` / `RAGRAF_JAVA_HOME` / `RAGRAF_JOERN_HEAP_GB` (CPG layer) · `RAGRAF_GATE_MODE` (default `gate` decision mode).

---

## What this page does not cover

- **Subcommand help is the authority for phrasing.** The tables here restate `ragraf <subcommand> --help` in English; where a line and the help disagree, the help on the installed version wins. The descriptions of `init`, `ensure`, `register`, `index`, `reindex`, `check`, `drift`, `drop` and `selftest` are carried over from the previous edition of this page: those help screens were not part of the 2026-11-10 capture, so treat their flag lists as unverified until `ragraf <command> --help` confirms them.
- **Flags, not values.** The page lists which flags exist and which set they belong to. It does not enumerate every accepted value of every free-form argument (paths, FQNs, dates), and it does not describe what each operation returns — that is [04 · Operations Reference](04-Operations-Reference).
- **No behaviour promises** beyond the exit-code contract: which operation answers with a refusal on which edition comes from the edition baseline, not from this page.
