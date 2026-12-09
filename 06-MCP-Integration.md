# MCP Integration

*The stdio server an agent launches: 94 tools, how each one maps to a facade operation, ready-made client configurations, the handshake check, and the working regimen that keeps conclusions honest.*

---

## 1. What the MCP server is

There are **94 tools**. The server is a stdio process that the agent launches: no network is used and no port is opened.

As the client sees it, a tool is named `ragraf_<operation>` — the facade operation with a prefix. The rule has meaningful exceptions, and they are listed rather than hidden: 70 tools are their operation one-for-one, 13 tools have their own job, and 6 facade operations have no tool at all (§4–§6).

The `readOnlyHint` / `destructiveHint` hints come from the tool metadata (`_TOOL_META` in `src/ragraf/mcp_server.py`): the client shows them to a human before the call and may require confirmation. **A hint is not a permission** — it describes behaviour.

Tools are called as functions with named arguments; the server hands the parameters and their schemas to the client itself, so the interface never diverges from the code:

```text
ragraf_ensure(root="<project directory>")
ragraf_search(query="where the licence is issued", limit=5)
ragraf_callers(fqn="Site\\Support\\Locale::htmlLang")
```

## 2. Launching the server over stdio

RAGRAF speaks **JSON-RPC 2.0 over stdio** (MCP protocol version `2024-11-05`). There is no HTTP and no daemon — the client spawns the process.

```json
{
  "mcpServers": {
    "ragraf": {
      "type": "stdio",
      "command": "<RAGRAF>/.venv/Scripts/python.exe",
      "args": [
        "<RAGRAF>/tools/ragraf-mcp.py",
        "--project", "<corpus config>",
        "--agent", "<agent name>",
        "--agent-kind", "external"
      ],
      "env": { "PYTHONIOENCODING": "utf-8", "PYTHONUTF8": "1" }
    }
  }
}
```

| Arg | Required | Meaning |
|---|---|---|
| `--project` | **yes** | path to the corpus config. Create it with `ragraf init <project-dir>` (the command prints the path) |
| `--agent` | no | agent name for per-agent statistics; without it, `clientInfo` from `initialize` is used, else `unknown` |
| `--agent-kind` | no | `autoclaw · external · internal` — family-level statistics |
| `--debug` | no | verbose server logging to stderr |

| Environment | Meaning |
|---|---|
| `PYTHONIOENCODING` | `utf-8` — for clients that do not pass UTF-8 themselves |
| `PYTHONUTF8` | `1` — same reason |

Three practical rules:

1. **Use the interpreter of the installation explicitly** (`<RAGRAF>/.venv/Scripts/python.exe` on Windows, `<RAGRAF>/.venv/bin/python` on POSIX). A bare `python` resolves to whatever happens to be first in `PATH`.
2. **The `--project` path is absolute.** Most clients cannot set the working directory of the spawned process, so a relative path resolves somewhere else and the server starts against the wrong corpus — or none.
3. The config directory `config/` is machine-local and git-ignored by design — see [Configuration](07-Configuration).

> If `--project` is omitted in a client that has the `ragraf_use_project` tool, the corpus is then chosen by hand. That is a deliberate trade, not a default: an accidentally substituted corpus is a source of false facts.

## 3. Per-client configuration

### Cline and Cursor

Both clients accept the same `mcpServers` block — the one in §2.

- **Cursor**: `Settings → MCP → Add new MCP server`, or the `.cursor/mcp.json` file in the project root.
- **Cline** (VS Code extension): `MCP Servers → Edit MCP Settings`, the `cline_mcp_settings.json` file.

### AutoClaw

AutoClaw has two independent channels, and this matters: the CLI works immediately, MCP is added in the interface.

| Interface field | What to enter |
|---|---|
| Name | `RAGRAF` (the identifier `ragraf` is derived from it) |
| Type | `Local program` |
| Launch command | `<RAGRAF>/.venv/Scripts/python.exe` |
| Arguments | `tools/ragraf-mcp.py --project <corpus config> --agent AutoClaw --agent-kind autoclaw` |
| Environment variables | empty |

The environment is left empty on purpose: the host passes only an allow-list of variables to the child process, and RAGRAF enables UTF-8 for its own stdio. A superfluous variable is one more reason for a start-up failure. The working directory cannot be set through the interface, so `--project` is mandatory.

Tool names reach the model as `source_ragraf_ragraf_search` — the `source_` prefix is added by the host itself.

### Claude Code

Two paths, both work. The plugin installs the whole integration — server, four hooks, the skill and two slash commands:

```text
/plugin marketplace add paulmann/RAGRAF
/plugin install ragraf@ragraf
```

The installer is for when the hooks, the skill and the rules are also needed in one step:

```powershell
python tools/install_claude_code.py            # install and verify
python tools/install_claude_code.py --check    # state only
python tools/install_claude_code.py --dry-run  # show what will be done
python tools/install_claude_code.py --remove   # remove (with backups)
```

It writes to four places, each one checkable: the MCP server in `~/.claude.json` (added with `claude mcp add-json`, not by editing the file), hooks in `~/.claude/settings.json` (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `Stop`), rules in `~/.claude/CLAUDE.md`, the skill in `~/.claude/skills/ragraf-core/`. Permissions are widened only for `mcp__ragraf__*`.

What the hooks do, the token cost and the boundaries: [14 · Claude Code Plugin](14-Claude-Code-Plugin).

### DeepSeek Harness

Connecting is done with the `ragraf-dsh` plugin, not by editing the profile by hand:

```powershell
python tools/install_dsh_plugin.py install --profile desktop
python tools/install_dsh_plugin.py check   --profile desktop   # state and instruction budget
python tools/install_dsh_plugin.py remove  --profile desktop   # rollback
```

Two constraints worth knowing in advance: the hook configuration and the plugin layers are read **once at start-up** (restart the application, otherwise there are no hooks), and the profile's `AGENTS.md` is limited by the instruction budget (65 536 bytes) — an oversized file is discarded whole, and the rules never reach the model.

### MultiTool

MultiTool is an Electron desktop app (an opencode-compatible host, product name on this machine: `MultiTool 1.0.20261207`). It speaks MCP stdio; the server is registered in `~/.config/gigatool/opencode.json` (global) or a project-local `opencode.json` / `gigatool.json`.

```json
{
  "mcp": {
    "ragraf": {
      "type": "local",
      "command": [
        "ragraf-mcp",
        "--agent",
        "MultiTool",
        "--agent-kind",
        "external"
      ],
      "environment": {
        "RAGRAF_AGENT": "MultiTool",
        "RAGRAF_AGENT_KIND": "external",
        "PYTHONUTF8": "1",
        "PYTHONIOENCODING": "utf-8"
      },
      "enabled": true,
      "timeout": 180000
    }
  }
}
```

Notes specific to this client:

- **Attribution.** The host reports `clientInfo.name = "opencode"`, so without the explicit `--agent MultiTool --agent-kind external` (or the same env values) the client is indistinguishable from plain OpenCode in the usage log. Statistics: `ragraf.py -p <config> usage`, section "by agent".
- **Rules for the agent** go into `%USERPROFILE%\.config\gigatool\AGENTS.md` (global instructions) or a project `AGENTS.md`; the block `integrations/CLI-FIRST.md` is the ready-made fragment.
- **Pro/Enterprise** capabilities are plain `ragraf_*` tools in this client: `ragraf_secret_*` / `ragraf_broker_*` (password vault and secret broker), `ragraf_siem_*`, `ragraf_sso_*`, `ragraf_attest_bundle`, `ragraf_contract_*`, `ragraf_bench_run`, `ragraf_communities`. A full guide with ready prompts: <https://ragraf.ru/ru/integrations/multitool/>.

### Any MCP client, and working without an agent

A client that supports the stdio transport is connected with the same block: the command is the interpreter, the arguments are `tools/ragraf-mcp.py`, `env` holds the two UTF-8 variables.

Without an agent RAGRAF works as an ordinary command — `ragraf ensure`, `ragraf query <operation> --json`, `ragraf index`, `ragraf status`. That is the right shape for scripts and CI: a return code and JSON instead of a dialogue. See [05 · CLI Reference](05-CLI-Reference).

## 4. Tool → operation

The operation column links to the page of that operation; the tool column is the name the agent passes. The 87 operation pages are indexed on [Operations A–Z](Operations-Index).

**Measured surface: 94 tools, 87 facade operations.** 73 tools are their operation one-for-one, the remaining 13 stand on their own (§5), and 6 operations have no tool of their own (§6). Paid-level tools appear only at the licence level that opens them.

| Tool | Facade operation | Hint | Required parameters |
|---|---|---|---|
| `ragraf_attest_bundle` | [`attest_bundle`](op-attest_bundle) | changes state | — |
| `ragraf_broker_issue` | [`broker_issue`](op-broker_issue) | changes state | `secret` |
| `ragraf_broker_rotate` | [`broker_rotate`](op-broker_rotate) | changes state (destructive) | — |
| `ragraf_callees` | [`callees`](op-callees) | read-only | `fqn` |
| `ragraf_callers` | [`callers`](op-callers) | read-only | `fqn` |
| `ragraf_catalog` | [`catalog`](op-catalog) | read-only | — |
| `ragraf_class_usage` | [`class_usage`](op-class_usage) | read-only | — |
| `ragraf_code` | [`code`](op-code) | read-only | — |
| `ragraf_compact` | [`compact`](op-compact) | changes state (destructive) | — |
| `ragraf_context` | — (own tool) | read-only | — |
| `ragraf_contract_diff` | [`contract_diff`](op-contract_diff) | read-only | `before`, `after` |
| `ragraf_contract_drift` | [`contract_drift`](op-contract_drift) | read-only | — |
| `ragraf_contract_pin_approve` | [`contract_pin_approve`](op-contract_pin_approve) | changes state | — |
| `ragraf_contract_pin_history` | [`contract_pin_history`](op-contract_pin_history) | read-only | — |
| `ragraf_contract_pin_sample` | [`contract_pin_sample`](op-contract_pin_sample) | may change state | — |
| `ragraf_contract_pin_status` | [`contract_pin_status`](op-contract_pin_status) | read-only | — |
| `ragraf_db_cross` | [`db_cross`](op-db_cross) | read-only | — |
| `ragraf_db_drift` | [`db_drift`](op-db_drift) | read-only | — |
| `ragraf_db_relations` | [`db_relations`](op-db_relations) | read-only | `table` |
| `ragraf_db_sample` | [`db_sample`](op-db_sample) | read-only | `table` |
| `ragraf_db_schema` | [`db_schema`](op-db_schema) | read-only | — |
| `ragraf_db_table` | [`db_table`](op-db_table) | read-only | `table` |
| `ragraf_dead_code` | [`dead_code`](op-dead_code) | read-only | — |
| `ragraf_dependents` | [`dependents`](op-dependents) | read-only | — |
| `ragraf_diff` | [`diff`](op-diff) | read-only | — |
| `ragraf_doc_asof` | [`doc_asof`](op-doc_asof) | read-only | `query`, `date` |
| `ragraf_doc_get` | [`doc_get`](op-doc_get) | read-only | `locator` |
| `ragraf_doc_ocr` | [`doc_ocr`](op-doc_ocr) | read-only | — |
| `ragraf_doc_relations` | [`doc_relations`](op-doc_relations) | read-only | — |
| `ragraf_doc_search` | [`doc_search`](op-doc_search) | read-only | `query` |
| `ragraf_doc_search_levels` | [`doc_search_levels`](op-doc_search_levels) | read-only | `query` |
| `ragraf_doc_status` | [`doc_status`](op-doc_status) | read-only | — |
| `ragraf_doc_validate` | [`doc_validate`](op-doc_validate) | read-only | — |
| `ragraf_drift_ack` | [`drift_ack`](op-drift_ack) | changes state | `entry_ids` |
| `ragraf_drift_report` | [`drift_report`](op-drift_report) | read-only | — |
| `ragraf_duplicates` | [`duplicates`](op-duplicates) | read-only | — |
| `ragraf_edge_evidence` | [`edge_evidence`](op-edge_evidence) | read-only | `fqn` |
| `ragraf_ensure` | — (own tool) | changes state | — |
| `ragraf_entity_neighbors` | [`entity_neighbors`](op-entity_neighbors) | read-only | `entity` |
| `ragraf_entrypoints` | [`entrypoints`](op-entrypoints) | read-only | — |
| `ragraf_excludes` | [`excludes`](op-excludes) | changes state | — |
| `ragraf_freshness` | [`freshness`](op-freshness) | changes state | — |
| `ragraf_global_overview` | [`global_overview`](op-global_overview) | read-only | — |
| `ragraf_impact` | [`impact`](op-impact) | read-only | `target` |
| `ragraf_index_status` | [`index_status`](op-index_status) | read-only | — |
| `ragraf_license_offline` | [`license_offline`](op-license_offline) | changes state | — |
| `ragraf_live_read` | [`live_read`](op-live_read) | read-only | `path` |
| `ragraf_neighbors` | [`neighbors`](op-neighbors) | read-only | — |
| `ragraf_note` | [`note`](op-note) | changes state | `text` |
| `ragraf_notes` | [`notes`](op-notes) | read-only | — |
| `ragraf_policy_trace` | [`policy_trace`](op-policy_trace) | read-only | `symbol` |
| `ragraf_preflight` | [`preflight`](op-preflight) | read-only | — |
| `ragraf_quality_diff` | [`quality_diff`](op-quality_diff) | read-only | — |
| `ragraf_quality_pair` | [`quality_pair`](op-quality_pair) | read-only | — |
| `ragraf_quality_prune` | [`quality_prune`](op-quality_prune) | changes state (destructive) | — |
| `ragraf_quality_suite` | [`quality_suite`](op-quality_suite) | changes state | — |
| `ragraf_quality_trace` | [`quality_trace`](op-quality_trace) | changes state | — |
| `ragraf_references` | [`references`](op-references) | read-only | `fqn` |
| `ragraf_repo_map` | [`repo_map`](op-repo_map) | read-only | — |
| `ragraf_route` | [`route`](op-route) | read-only | `query` |
| `ragraf_routes` | [`routes`](op-routes) | read-only | — |
| `ragraf_schema` | [`schema`](op-schema) | read-only | — |
| `ragraf_search` | [`search`](op-search) | read-only | `query` |
| `ragraf_search_multi` | [`search_multi`](op-search_multi) | read-only | `queries` |
| `ragraf_secret_delete` | — (own tool) | changes state (destructive) | `name` |
| `ragraf_secret_grant` | — (own tool) | changes state | `name` |
| `ragraf_secret_list` | — (own tool) | read-only | — |
| `ragraf_secret_policy` | — (own tool) | read-only | — |
| `ragraf_secret_reveal` | — (own tool) | read-only | `name` |
| `ragraf_secret_revoke` | — (own tool) | changes state | `name`, `agents` |
| `ragraf_secret_set` | — (own tool) | changes state | `name`, `value` |
| `ragraf_secret_show` | — (own tool) | read-only | `name` |
| `ragraf_siem_export` | [`siem_export`](op-siem_export) | changes state | — |
| `ragraf_siem_test` | [`siem_test`](op-siem_test) | changes state | — |
| `ragraf_slice` | [`slice`](op-slice) | read-only | `fqn` |
| `ragraf_sso_login` | [`sso_login`](op-sso_login) | changes state | — |
| `ragraf_sso_map_roles` | [`sso_map_roles`](op-sso_map_roles) | read-only | — |
| `ragraf_stale_cascade` | [`stale_cascade`](op-stale_cascade) | changes state | — |
| `ragraf_symbol` | [`symbol`](op-symbol) | read-only | `name` |
| `ragraf_table_usage` | [`table_usage`](op-table_usage) | read-only | `table` |
| `ragraf_task` | — (own tool) | changes state | — |
| `ragraf_task_stats` | [`task_stats`](op-task_stats) | read-only | — |
| `ragraf_themes` | [`themes`](op-themes) | read-only | — |
| `ragraf_usage` | — (own tool) | read-only | — |
| `ragraf_use_project` | — (own tool) | changes state | `project` |
| `ragraf_write_check` | [`write_check`](op-write_check) | read-only | `table` |

**There is no graph-query tool and there will be none** (FT-15). An attempt to pass `MATCH ... RETURN` is rejected with JSON-RPC `-32602`.

> ⚠️ Known issue: the rejection filter is substring-based and can false-positive on legitimate text arguments containing words like `return ` (e.g. a search query "when does the function return false"). Tracked as defect C-02 / roadmap R-SEC-2 — the structural guarantee (no query endpoint) is what actually enforces FT-15.

Per-operation semantics, parameters and reading rules: [04 · Operations Reference](04-Operations-Reference).

## 5. The 13 tools with their own job

These do not map to a facade operation, and they are not "extra" names. Each of the 13 has a job of its own:

- `ragraf_ensure` — find the corpus by project directory, bring it up to date or create it; the first call of any session.
- `ragraf_use_project` — select the corpus explicitly when a session has more than one.
- `ragraf_context` — show which corpus is selected and on what grounds (works with no selection as well).
- `ragraf_task` — name the task so that calls are attributed to it in the statistics.
- `ragraf_usage` — call statistics and an estimate of the effect of adoption.
- `ragraf_secret_list` — the secret vault: what is stored, without values.
- `ragraf_secret_show` — metadata of a single record.
- `ragraf_secret_reveal` — hand the value to an agent with a reason and an audit entry.
- `ragraf_secret_set` — store a secret (one that was encountered, or a new one).
- `ragraf_secret_policy` — agent rights to write to the vault.
- `ragraf_secret_grant` — grant the right to a specific agent.
- `ragraf_secret_revoke` — revoke the right.
- `ragraf_secret_delete` — delete the record (the history stays in the audit).

## 6. The 6 operations without an MCP tool

`calibrate`, `gate`, `shared_index_publish`, `shared_index_query`, `shared_index_status`, `task_set`.

The reason is the same in every case: these are actions of the contour administrator — building the check suite, publishing the shared index, labelling a task from the console — that a human performs with a CLI command. The agent deliberately cannot reach them: silently publishing the shared index or rebuilding the check suite from an agent session would be a change to the contour made without a human decision.

## 7. How MCP differs from the CLI

| Property | CLI | MCP |
|---|---|---|
| Who calls | a human or a script | an agent from a session |
| Transport | a process, arguments, stdout | JSON-RPC over stdio |
| Response | JSON on stdout (`--json`) or text | a structured tool result |
| Corpus selection | `-p <config>` | `ragraf_use_project` / `ragraf_ensure` |
| Error | exit code and refusal text | a refusal with `kind` and `next_action` |

## 8. Verifying the connection

### The handshake, without a client

```powershell
$init  = '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0"}}}'
$ready = '{"jsonrpc":"2.0","method":"notifications/initialized"}'
$list  = '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
$init, $ready, $list | & "<RAGRAF>/.venv/Scripts/python.exe" "<RAGRAF>/tools/ragraf-mcp.py" --project "<corpus config>" --agent probe
```

Expect `serverInfo` in response 1 and **94 tools** in response 2.

### In any client

Three steps, each one observable:

1. **The server has started** — the client interface shows a connection status, and the log has no process crash.
2. **The tools are visible** — the tool list contains `ragraf_*` (for AutoClaw — `source_ragraf_*`, for a Claude Code plugin — `mcp__plugin_ragraf_ragraf__*`).
3. **An answer arrives** — `ragraf_ensure` returns `status`, `ragraf_search` returns hits with `path:line` and `index_rev`.

Then, as the **first call of the session**, ask for `ragraf_index_status`: it reports the revision, parse completeness and capability, and tells you whether the facts you are about to use describe the present.

If step 3 answers with a refusal, that is not a broken connection: the refusal `kind` (`no_index`, `stale_index`, …) names the next step. See [10 · Troubleshooting](10-Troubleshooting).

### Protocol notes for client authors

- **Lifecycle:** `initialize` → the server answers `protocolVersion: 2024-11-05`, `capabilities.tools.listChanged: false`, `serverInfo {name: "ragraf", version}` → `notifications/initialized` → `tools/list` / `tools/call` / `ping`.
- **Errors:** unknown method → `-32601`; query-language attempt → `-32602`; unknown tool → `isError: true` content (per MCP); operation-layer refusal → a normal result with `error` and exit-code-3 semantics surfaced in the payload.
- **Known protocol gaps** (roadmap R-MCP-1): the server replies to unknown *notifications* (JSON-RPC forbids it); no negotiation against newer protocol versions (`2025-03-26`, `2025-06-18`); telemetry attribution falls back to `clientInfo.name`.
- **Telemetry:** every `tools/call` is journaled (op, rev, capability, duration, found, fact counts, chars, arg hash+digest, agent, task). Read it back with `ragraf_usage`. Reading usage never writes.

## 9. The working regimen

**`ragraf_index_status` is the recommended first call of a session.** It is read-only and cheap, and it says what the index can currently answer. Where work is about to begin on a corpus that may have moved on — a new session, a new directory, an agent that does not know which corpus it is on — start with `ragraf_ensure`, which brings the corpus to date and reports `status`, and then read the state.

### Before any task

```
0. ragraf_ensure        → find the corpus, bring it up to date (may reindex) — where work starts
1. ragraf_index_status  → revision, parse completeness, capability, ledger size
2. ragraf_drift_report  → if the ledger is non-empty: account for divergences BEFORE any conclusions
```

Between the index and the code there may be differences: the index is immutable within a revision while the code has been edited. An agent that skips the ledger may rely on a fact that is already false — and not notice.

### Question → tool map

| The agent asks | Tool |
|---|---|
| "where does this live?" | `ragraf_symbol`; unsure → `ragraf_search` |
| "how is the module built?" | `ragraf_repo_map` (budget; `chars_used` is actual volume) |
| "who calls this?" / "what does it call?" | `ragraf_callers` / `ragraf_callees` |
| "what breaks if I change it?" | `ragraf_impact` — **mandatory before the edit** |
| "where else is it used?" | `ragraf_references` |
| "what data flows here?" | `ragraf_slice` (only at `capability=full`) |
| "what's in the table / who touches it?" | `ragraf_schema` · `ragraf_table_usage` |
| "is this write valid?" | `ragraf_write_check` — **before writing SQL** |
| "who gets this permission?" | `ragraf_policy_trace` |
| "what is this fragment?" | `ragraf_search` + `with_text: true` (address+text in one call) |
| "show me that place in detail" | `ragraf_code` + `entry_ids` from the hit |

### Hard rules for the agent

1. **Whole-file reads are the last resort** — after "not found" or a `stale` mark.
2. **A fact with `stale_warnings` is not a basis for conclusions** — `ragraf_live_read` first.
3. **Bodies don't arrive in `impact`/`slice`/`repo_map`** — by design; fetch them with `search with_text` or `code entry_ids` in ONE call if needed.
4. **Separate `stated` from `derived`** — conclusions on `derived` are "requires verification".
5. **Respect `capability`** — `degraded` means slices/flows are unavailable (a refusal with a reason), not an empty result.
6. **Read `limits`** — every answer lists what it cannot see.
7. **The index is not updated mid-task** — edits go to the ledger.

### During and after the change effort

```
after edits:      ragraf drift --scan      (register deltas; index untouched)
extract-method:   → a slice_boundary entry appears; revisit conclusions around it after reindex
effort finished:  ragraf reindex           (new revision; ledger archived into a 3-section report)
```

## 10. Ready-to-paste `AGENTS.md` block

```markdown
## Code knowledge base (RAGRAF)

Before working with code, use RAGRAF instead of reading files blind.

Order:
0. `ragraf_ensure` — find the corpus and bring it up to date (it may reindex).
1. `ragraf_index_status` — index state: revision, parse completeness, capability.
2. `ragraf_drift_report` — if the ledger is non-empty, account for divergences first.
3. Questions about code — through operations: `ragraf_symbol`, `ragraf_callers`,
   `ragraf_impact`, `ragraf_search`, `ragraf_repo_map`.
4. `rg` and whole-file reads — only if the index answered "not found" or a fact is
   marked `stale` (then `ragraf_live_read` first).
5. Before an edit touching a public method or a table, `ragraf_impact` is mandatory.
6. After edits: `ragraf drift --scan` (the index is NOT updated).
7. When the change effort is done: `ragraf reindex`.

Forbidden:
- writing graph queries (Cypher/CPGQL) — only the fixed operation set exists;
- relying on a `stale`-marked fact without a prior `ragraf_live_read`;
- treating `derived` links as proven;
- ignoring `limits` and `capability` in answers.
```

## 11. Troubleshooting

| Symptom | Most likely cause | What to do |
|---|---|---|
| The client marks the server as "starts and crashes" | the path to the interpreter, or a missing `--project` | read the process stderr — the server logs its own reason there |
| The server starts but no `ragraf_*` tool appears | the client was not restarted after the configuration change; a DSH profile is read once at start-up | restart the client and re-read the tool list |
| AutoClaw: the server is added but does not connect | reason code in the caption: `stdio_executable_not_found` — wrong interpreter path; `stdio_mcp_command_required` — empty command; `connected_source_slug_exists` — a server with that name already exists | fix the field the code names; the working directory cannot be set through the interface, so `--project` must be absolute |
| `python` is not found | non-standard installation | the installer and the plugin look for the interpreter themselves; a non-standard layout needs `RAGRAF_PYTHON`. `ragraf_launcher.py where` shows what was found |
| The plugin is installed, but there is no indexer | the plugin ships the wrapper, not the indexer | install RAGRAF itself, then re-check |
| The DSH profile ignores the rules | `AGENTS.md` exceeded the 65 536-byte instruction budget and was dropped whole | `install_dsh_plugin.py check --profile desktop` prints the effective budget and the current size |
| A call refuses instead of answering | not a connection problem: the index is missing, stale, or the capability is below what the operation needs | the refusal `kind` and `next_action` name the next step — see [10 · Troubleshooting](10-Troubleshooting) |
| `MATCH ... RETURN` is rejected with `-32602` | graph queries are not part of the surface (FT-15) | use the fixed operation set; a search query containing `return ` can also trip the filter (defect C-02) |
| Two clients show different tool prefixes | each host names tools its own way: `source_ragraf_*` (AutoClaw), `mcp__ragraf__*` (server registered in `~/.claude.json`), `mcp__plugin_ragraf_ragraf__*` (Claude Code plugin) | none — the permission check and the skill recognise all three forms |

For an AutoClaw connection the **Test** button should report `Connected · N tools`, where N is the number of tools in the build (94 as measured here).

---

*Next: [Configuration →](07-Configuration)*
