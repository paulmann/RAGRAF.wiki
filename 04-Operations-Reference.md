# Operations reference

*The complete list of RAGRAF facade operations: edition, what each one answers, the parameters it takes and where its answer stops.*

There are exactly **94 facade operations** — a fixed set. There is no graph query language, and none is planned: instead of a free-form "ask anything", the agent picks an operation from the list, and the answer carries a `file:line` address, the kind of evidence and the boundaries. The list below is built from the product code (`src/ragraf/facade.py`), so the names and the count match what is installed on your machine. The same measurement has a fingerprint: `3cb8055c3f28` — `python tools/surface_gen.py --check` prints it next to the counts, and a different value means a different surface, not a typo.

An operation name is what you pass to the CLI (`ragraf query <operation>`) and what follows `ragraf_` in the MCP tool name. The edition next to a name is the licence level that opens the operation: `community` works without a licence, `pro` and `enterprise` require a signed file.

Every operation below has its own page — click a name. The same list alphabetically, with the channels (MCP, CLI) marked row by row, is on [Operations A–Z](Operations-Index).

Channels around this list: [05 · CLI Reference](05-CLI-Reference) for invocation and exit codes, [06 · MCP Integration](06-MCP-Integration) for the tool names and their hints.

---

## How to read an answer

Every answer is the same envelope, whatever the operation:

| Field | What it means |
|---|---|
| op | which operation answered |
| index_rev | which index revision supplied the facts |
| capability | `full`, `text-only` or `degraded` — what was built in this revision |
| edition, features | which edition is in force and which capabilities are open |
| drift | divergence between the index and the code at the moment of the answer |
| provenance | where the fact came from: index, graph or database |
| limits | what the operation does not show — never empty when a boundary exists |
| stale_warnings | which facts went stale, and why |
| found | whether an answer was found at all |
| result | the data itself |

Project rule: if a fact cannot be confirmed, it is not served as confirmed — it is either labelled `derived`, or named in `limits`, or the operation refuses (the kinds of refusal are on the [10 · Troubleshooting](10-Troubleshooting) page).

---

## Navigation and reading

Answering a question about the code without reading whole files. Also the state of the corpus: freshness, the map, the registry.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`search`](op-search) | community | Hybrid search: lexis + vectors (RRF), every hit with its provenance | `query`, `limit`, `kinds`, `with_text` |
| [`search_multi`](op-search_multi) | community | 1a. Search "in one answer": several queries, copies, encodings (P1-1) | `queries`, `limit`, `scope`, `regex` |
| [`symbol`](op-symbol) | community | A symbol: kind, file, lines, signature | `name`, `path`, `limit`, `answer` |
| [`references`](op-references) | community | Every place a symbol is used | `fqn`, `limit`, `min_confidence` |
| [`code`](op-code) | community | Symbol bodies — only on an explicit request | `fqn`, `path`, `style`, `limit` |
| [`live_read`](op-live_read) | community | Reading the current file, highlighting what differs from the index (FT-31) | `path`, `start`, `end` |
| [`neighbors`](op-neighbors) | community | Neighbouring contours: a ready implementation of the same stack | `query`, `name`, `limit`, `per_corpus` |
| [`route`](op-route) | community | The route: where the material lives and which local index answers | `query`, `limit`, `verify` |
| [`freshness`](op-freshness) | community | Index freshness: whether the corpus checksum matches the code | `force`, `auto_reindex` |
| [`repo_map`](op-repo_map) | community | Repository map: modules → files → key symbols, within a token budget | `scope`, `budget_tokens`, `detail` |
| [`catalog`](op-catalog) | community | Registry of projects: what is indexed, when, with which checksums | — |
| [`skill_catalog`](op-skill_catalog) | pro | Which skills the corpus carries and what reading each one costs, before any body is read | — |
| [`skill_load`](op-skill_load) | pro | The skill body page by page, with `sha256` and `next_offset`; `next_offset=0` means there is no continuation | `name`, `offset`, `limit` |
| [`skill_reference`](op-skill_reference) | pro | A `reference/<name>.md` file of a skill by name; anything with a directory in it is refused with `path_jail` | `name`, `file` |

**What it does not show.** Search answers "where the text looks like the question", not "where the answer is": lexis and vectors decide, not meaning. A symbol is found by name, so a rename without reindexing yields the old picture.

## Code graph

Links between symbols and the price of an edit. Every edge carries its kind of evidence: confirmed by the analyser, or inferred from the name.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`callers`](op-callers) | community | Who calls it | `fqn`, `depth`, `hard_only`, `limit` |
| [`callees`](op-callees) | community | What it calls (the confidence threshold is a parameter, stage 10) | `fqn`, `depth`, `hard_only`, `limit` |
| [`impact`](op-impact) | community | What a change will touch. Proven and heuristic links kept apart (FT-18) | `target`, `mode`, `depth`, `limit` |
| [`slice`](op-slice) | community | Structural slice: nodes + edges + lines, WITHOUT function bodies (FT-19) | `fqn`, `direction`, `limit`, `min_confidence` |
| [`edge_evidence`](op-edge_evidence) | community | A function's edges with their evidence: kind, how it was bound, coordinate | `fqn`, `kind`, `limit` |
| [`diff`](op-diff) | community | P2-1. What changed between revisions: files, symbols, edges, regressions | `since`, `limit` |

**What it does not show.** Static analysis does not see dynamic calls: `call_user_func`, reflections, method-name strings. An inferred link is labelled `derived` and does not count as evidence — the answer gives its number in `limits`.

## Documents

The document layer: fragment address, structure, markup validation, scan recognition, the document graph.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`doc_search`](op-doc_search) | community | Search across document chunks: the fact, its address, its provenance | `query`, `limit`, `kind`, `doc` |
| [`doc_crop`](op-doc_crop) | enterprise | Visual evidence crop of a document: PDF page (around a found quote), Excel sheet range, slide, Word table | `locator`, `quote`, `dpi`, `inline` |
| [`doc_get`](op-doc_get) | community | Text by document address, with provenance: from the index or from disk | `locator`, `with_provenance`, `asof` |
| [`doc_status`](op-doc_status) | community | State of the document layer: statuses, reasons, budgets | `doc_id` |
| [`doc_validate`](op-doc_validate) | community | Checking the integrity of the chunking: a verdict, not an impression | `doc_id` |
| [`doc_search_levels`](op-doc_search_levels) | community | Dual-level search: local facts and the global level in one answer | `query`, `limit`, `mode` |
| [`doc_ocr`](op-doc_ocr) | pro | State of the OCR capability and the decision for one particular file | `path` |
| [`entity_neighbors`](op-entity_neighbors) | pro | An entity's neighbours in the document graph: each with the address of its citation | `entity`, `depth`, `kind`, `limit` |
| [`doc_relations`](op-doc_relations) | pro | Document links through shared entities: addresses on both sides | `doc`, `entity`, `limit`, `asof` |
| [`themes`](op-themes) | pro | Themes of the document graph: participants, addresses and a summary, where one exists | `scope`, `limit` |
| [`global_overview`](op-global_overview) | pro | Map of the document graph: how much of what, and which themes dominate | `limit` |

**What it does not show.** A fragment address is not meaning: a document answers "where it is written", and the parsing provenance explains how the fragment was obtained. Scan recognition does not repair the quality of the original.

## Provenance and staleness

From which document, and up to which date, a fact holds; what to recompute if the inputs changed.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`doc_asof`](op-doc_asof) | pro | Search across documents valid on a date (the validity interval) | `query`, `date`, `limit`, `kind` |
| [`dependents`](op-dependents) | pro | What relied on a fact: direct and transitive dependencies along the edges | `fact`, `locator`, `depth`, `include_stated` |
| [`stale_cascade`](op-stale_cascade) | pro | What to recompute after the inputs change: a cascade along fact → fact edges | `changed`, `depth`, `apply`, `clear` |

**What it does not show.** The validity interval comes from the document, not from reality: if an edition is undated, the boundary is stated honestly but does not become exact.

## Index quality

Checks on the index itself: check suites, comparison of runs, traces of confirmed failures, threshold calibration.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`quality_trace`](op-quality_trace) | pro | Trace of a confirmed failure: record it, show it, replay it | `action`, `case_id`, `trace_id`, `session` |
| [`quality_suite`](op-quality_suite) | pro | Index check suite: chunk size, signatures, vector, mode, breakdown | `label`, `record`, `session` |
| [`quality_diff`](op-quality_diff) | pro | Breakdown of the divergences between two quality runs | `from_run`, `to_run` |
| [`quality_pair`](op-quality_pair) | pro | Paired run: the same fixed cases, two runs, a verdict per case | `from_run`, `to_run` |
| [`quality_prune`](op-quality_prune) | pro | Thinning the quality-run journal: a copy, a confirmation, entry numbers | `keep`, `dry_run`, `confirm` |
| [`gate`](op-gate) | community | P3-1 (§3.2). Gate decision on a tool call: allow / ask / deny | `payload`, `mode` |
| [`calibrate`](op-calibrate) | community | Threshold calibration (FT-11 of the specification) | `kind`, `samples` |

**What it does not show.** Index checks judge the index, not the product: a green suite means "the index is consistent with itself", not "the answers are correct".

## Corpus structure

What is indexed, what is not, and why: exclusions, copies, entry points, dead code, divergences and their journal.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`duplicates`](op-duplicates) | community | 12b. File copies: "one name with numbers" groups and byte-identical ones (P1-2) | `scope`, `limit` |
| [`entrypoints`](op-entrypoints) | community | 12a. Entry points and file reachability (P1-2) | `path`, `scope`, `limit` |
| [`dead_code`](op-dead_code) | community | 12c. Files and routines with no references and outside reachability (P1-2) | `scope`, `limit` |
| [`excludes`](op-excludes) | pro | P2-4. Profile of "noisy" directories: what is excluded and what that costs | `action`, `dirs`, `force` |
| [`preflight`](op-preflight) | pro | Price and boundaries BEFORE indexing: what it will cost and what will not be covered | `root`, `sample` |
| [`drift_report`](op-drift_report) | community | Journal of divergences | `since`, `limit` |
| [`drift_ack`](op-drift_ack) | community | Acknowledging deltas: appending an ack, WITHOUT deleting the entry (FT-36) | `entry_ids`, `note`, `by_whom` |

**What it does not show.** Exclusions and dead code are a static verdict: code called from outside the corpus looks dead, and generated code looks like a duplicate.

## Databases

Schema, relations, sample rows, reads and writes, permissions and routes — before a query reaches the database.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`schema`](op-schema) | community | Database schema from the project's migrations (M2, P1-4) | `table`, `limit` |
| [`db_schema`](op-db_schema) | community | Structure of the live databases: tables, columns, types, indexes | `table`, `database`, `limit` |
| [`db_table`](op-db_table) | community | One table in detail: columns, indexes, relations, hidden fields | `table`, `database` |
| [`db_relations`](op-db_relations) | community | Table relations: declared and inferred from names, kept separate | `table` |
| [`db_sample`](op-db_sample) | community | Sample rows of a table: a snapshot marked with its staleness | `table`, `database` |
| [`db_drift`](op-db_drift) | community | What changed: between revisions AND between migrations and the database (P1-4) | `previous_rev` |
| [`db_cross`](op-db_cross) | community | "Code ↔ database" reconciliation: what does not match and who does what | — |
| [`table_usage`](op-table_usage) | community | Who reads a table and who writes it (U4, U5) | `table`, `limit`, `mode` |
| [`write_check`](op-write_check) | community | Checking the write plan against the schema BEFORE execution (U1) | `table`, `columns`, `operation`, `values` |
| [`policy_trace`](op-policy_trace) | community | Tracing decisions about permissions (U6) | `symbol`, `action`, `depth`, `limit` |
| [`class_usage`](op-class_usage) | community | Presentation classes: where each is defined, where used, what diverges | `name`, `limit`, `mode` |
| [`routes`](op-routes) | community | Routes and entry points: registrations and markup links (P1-3) | `path`, `limit` |

**What it does not show.** The schema is read from the database or from the code; a divergence between the two is named but not repaired. Permissions are a condition in the code, not a check on the server.

## Corpus administration

State, compact storage, notes and task labels — a service layer that answers nothing about the code, but without which the work cannot be done.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`index_status`](op-index_status) | community | Revision state, coverage, degradation, journal size | — |
| [`compact`](op-compact) | community | Retention policy: how much `.ragraf` takes up and what can be removed | `apply`, `vacuum`, `retain` |
| [`note`](op-note) | community | P2-3. Recording a note about a decision: short knowledge between sessions | `text`, `task`, `tags`, `path` |
| [`notes`](op-notes) | community | P2-3. Reading notes: by task and/or by a substring of the text | `task`, `query`, `limit` |
| [`task_set`](op-task_set) | community | P3-3. Naming the current task (`RAGRAF_TASK` without a client) | `name`, `clear` |
| [`task_stats`](op-task_stats) | community | P3-2 (§3.4). Report line for a task: what the work was evidenced by | `task`, `fmt`, `limit` |
| [`fact_store`](op-fact_store) | pro | Storing a fact with a key, a version and a lifetime; a second live record for the same key is refused with the current version | `subject`, `predicate`, `value`, `namespace`, `confidence`, `ttl_days`, `tags`, `path`, `task` |
| [`fact_recall`](op-fact_recall) | pro | Reading facts by substring, namespace or tags; expired ones only on an explicit request | `query`, `namespace`, `tags`, `include_expired`, `limit`, `now` |
| [`fact_replace`](op-fact_replace) | pro | Replacing a fact's value: a new version, the previous one kept in history with its reason | `fact_id`, `value`, `reason`, `confidence`, `ttl_days` |
| [`fact_forget`](op-fact_forget) | pro | Forgetting a fact: a tombstone and a reason in the notes journal, the record itself is not deleted | `fact_id`, `reason` |
| [`fact_history`](op-fact_history) | pro | All versions of a fact: replacements and the tombstone, each with its reason | `fact_id` |

**What it does not show.** Service operations change the state of the store, not the knowledge about the code: `compact` does not make the index fresher.

## External contours

The team's shared index, the secret broker, single sign-on, export to SIEM, attestation, the offline licence, contract pinning.

| Operation | Edition | What it answers | Parameters |
|---|---|---|---|
| [`shared_index_status`](op-shared_index_status) | pro | State of the corpus publication: whether it is open for reading and who is admitted | — |
| [`shared_index_publish`](op-shared_index_publish) | pro | Open or close the corpus publication, or change a client's admission | `action`, `label`, `port`, `note` |
| [`shared_index_query`](op-shared_index_query) | pro | Put a question to a published index at its address | `operation`, `params`, `url`, `timeout` |
| [`broker_issue`](op-broker_issue) | pro | Issuing a secret on request: a lease with a term, a grantor and a reason | `secret`, `agent`, `ttl_minutes`, `reason` |
| [`broker_rotate`](op-broker_rotate) | pro | Scheduled rotation of the value: `status` \| `plan` \| `run` | `secret`, `mode`, `every_days`, `value` |
| [`sso_login`](op-sso_login) | enterprise | OIDC sign-in: exchanging the authorisation code and verifying the id_token | `code`, `state`, `provider`, `redirect_uri` |
| [`sso_map_roles`](op-sso_map_roles) | enterprise | Mapping groups of the external directory onto panel roles | `groups` |
| [`siem_export`](op-siem_export) | enterprise | Exporting journals to an external SIEM after a cursor | `source`, `limit`, `dry_run` |
| [`siem_test`](op-siem_test) | enterprise | A trial delivery to the SIEM receiver | — |
| [`attest_bundle`](op-attest_bundle) | enterprise | Attesting a delivery: assemble a signed bundle or verify a ready one | `verify`, `out`, `bundle`, `tree` |
| [`license_offline`](op-license_offline) | enterprise | Offline licence for a closed contour: request, issue, acceptance, transfer | `mode`, `request`, `license`, `out` |
| [`contract_pin_status`](op-contract_pin_status) | enterprise | Pinning of operation signatures: what is confirmed, what has diverged | `limit` |
| [`contract_pin_approve`](op-contract_pin_approve) | enterprise | Confirm the current description of an operation (or of all of them) by a human | `op`, `everything`, `by`, `note`, `kind` |
| [`contract_drift`](op-contract_drift) | enterprise | Reconciling intent and code by FQN: modules, dependencies, contracts | `manifest_path`, `source` |
| [`contract_diff`](op-contract_diff) | enterprise | Changes to the contract between two releases: what appeared, what disappeared and what changed, with breaking and compatible kept apart | `before`, `after` |
| [`contract_pin_history`](op-contract_pin_history) | enterprise | History of the pinned set: who changed it, when, and from which hash to which, with a summary by author and by object | `kind`, `op`, `limit` |
| [`contract_pin_sample`](op-contract_pin_sample) | enterprise | Behaviour probe: what an operation actually returns, hashed without the volatile fields — the part a signature pin cannot see | `mode`, `op`, `limit`, `by`, `note`, `only_changed`, `except_ops` |

**What it does not show.** Contours need their own configuration (keys, certificates, shared directories); without it the operation refuses with an `edition` or `license` kind, rather than "working halfway".

---

## Example call

Both forms reach the same code — the CLI and MCP do not diverge. A `search` against the product corpus
(revision `rev-1503`); the field set is what the operation returns, one hit is shown, and the values
inside the hit stand in for whatever the corpus gives back:

```bash
python tools/ragraf.py -p config/ragraf.yaml query search "answer envelope" --limit 3
```

```json
{"op": "search", "index_rev": "rev-1503", "capability": "full", "found": true,
 "limits": ["static analysis; runtime dynamics not covered"],
 "result": [{"path": "src/ragraf/facade.py", "start_line": 214, "end_line": 296,
             "score": 9.7341, "why": "matched on: lexis", "source_kind": "file"}],
 "freshness": {"rev_id": "rev-1503", "stale": false, "verified_by": "fingerprint"}}
```

The same call through the MCP tool:

```text
ragraf_search(query="answer envelope", limit=3)
```

`found: true` is a hit, `found: false` with exit code 0 is "not found" — not a failure. Exit codes and the rest of the call surface are in [05 · CLI Reference](05-CLI-Reference); tool names and their read-only hints are in [06 · MCP Integration](06-MCP-Integration).

---

## What this page does not do

- **It does not promise operations that are not in the code.** The table is generated from `src/ragraf/facade.py`, and an operation that is not in that file is not in this page — none of them says "coming soon". If a capability is announced but its code is missing from your build, the operation refuses with a `feature` kind instead of returning an empty result.
- **It does not replace the answer's own boundaries.** Per-operation limits come back in the `limits` field of the answer, computed for the actual call; the paragraph under each table is the standing boundary, not the complete one for your corpus. Read `limits` before concluding anything.
- **It does not describe parameters field by field.** Column four lists the parameter names an operation accepts; their types, defaults and the shape of the result are visible in the answer itself, and in the operation's signature in `src/ragraf/facade.py`.
- **It does not cover the panel.** The admin panel is [09 · Admin Panel](09-Admin-Panel); the operations behind it are the ones in this list.

---

*Next: [05 · CLI Reference →](05-CLI-Reference) · Agent-side usage: [06 · MCP Integration →](06-MCP-Integration)*
