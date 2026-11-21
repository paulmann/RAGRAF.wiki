# RAGRAF Roadmap

This page holds two things: the release history of the product and the work that is still open. It is not a product plan in the forward sense — the item list at the bottom of the page is the 2026-10 plan, kept as-is so that its identifiers (`R-SEC-1`, `R-PERF-1`, …) keep pointing at something. That list has not been re-scored since it was written.

---

## Where the product stands

The shipped version is **0.12.0**, released 2026-11-22, on Python **>= 3.13**. The surface was re-measured for that release, and the first row of the table is the version the other five rows belong to:

| Measurement | Value |
|---|---|
| Version | 0.12.0 |
| Facade operations | **87** |
| MCP tools | **94** |
| CLI subcommands | **26** |
| `query` operation names | **82** |
| Capabilities | **22** — 6 Community, 8 Pro, 6 Enterprise (a Pro licence opens 16) |
| Python | >= 3.13 |

The counts are those of the release: the code in the tree and the release carry the same surface, so there is no work-tree figure beside a released one. The [Operations Reference](04-Operations-Reference), [MCP Integration](06-MCP-Integration) and [CLI Reference](05-CLI-Reference) pages carry the same figures, and `python tools/surface_counts.py` prints them from the code.

**An honest note on the plan below.** The detailed list was written before the 0.4–0.10 line existed, against the code as it stood in 2026-10. Since then eighteen releases closed most of what it lists — including every item it marked as a release blocker. Read as a status report, it therefore overstates what is still open: an item being described there does not mean the work is undone, and a `P0` mark there does not mean a release is blocked. The list is kept for identifier stability only.

---

## Release history

One row per release. "What it delivered" is the release note condensed to one line, not a summary of the whole tree at that moment.

| Version | Date | What it delivered | Surface | GitHub release |
|---|---|---|---|---|
| **0.12.0** | 2026-11-22 | fact memory and the skills catalog (two Pro capabilities, eight operations); the contract-pin layer closed by file; the checker grew to 49 checks | 87 ops · 94 tools · 22 capabilities | [v0.12.0](https://github.com/paulmann/RAGRAF/releases/tag/v0.12.0) |
| **0.11.0** | 2026-11-10 | Stages X6–X21: the contract contour finished — behaviour probes (`contract_pin_sample`), the change journal (`contract_pin_history`) and the release-to-release summary (`contract_diff`); release report and gate in the supply. Every operation page of this wiki was rebuilt from the code in the same release. | 79 ops · 86 MCP tools · 20 capabilities (Pro 14) | published |
| **0.10.0** | 2026-11-10 | Stages X7 and X8: the last three remainders of the nine plan blocks closed, the plan closed — eight blocks complete, one partial (the pin on a live corpus still needs a human confirmation). Added the `provenance` capability (Pro). | 76 ops · 83 MCP tools · 20 capabilities (Pro 14) | published |
| **0.9.0** | 2026-11-09 | Six stages: provenance of facts, one shared surface counter, intent anchors, behaviour cases, corpus inspection before indexing, and pinning of operation signatures. Added `provenance` (Pro). | 74 ops · 81 MCP tools · 20 capabilities (Pro 14) | tag + changelog |
| **0.8.0** | 2026-11-07 | `contract-drift` capability (Enterprise): the `contract_drift` operation compares an external declarative manifest — modules, dependencies, contracts, FQN bindings — with the computed graph and returns divergences addressed `file:line` (`unbound_fqn`, `stale_crosslink`, …). | — | tag + changelog |
| **0.7.0** | 2026-11-06 | Locks become an observable resource: the `locks` command reports the state of every lock file (corpus indexing and registry writes), with a verdict per lock — `alive`, `silent`, `dead`, `unknown`. | — | tag + changelog |
| **0.6.0** | 2026-11-05 | Document graph, themes, two-level search: a layer of document facts (entities, mentions, relations, addressed `path:line`), deterministic entity clusters, two-level retrieval. | — | tag + changelog |
| **0.5.6** | 2026-10-31 | Honesty of the evidence kind, and of the checks themselves (stages 10 and 11): dead-end edges 249 → 0, measured 2026-10-30 on rev-0925. | — | tag + changelog |
| **0.5.5** | 2026-10-30 | Provability of the call graph (stage 8): `evidence.py` records *how* an edge was established — `stated` alone had covered three different ways of finding one. | — | tag + changelog |
| **0.5.4** | 2026-10-30 | `.ragraf` storage policy as a module (stage 9): cleanup planning, sizes of the three stores and the `cpg` directory, CPG artifacts per revision, `VACUUM` by free-page threshold, protection of the active revision. The motivating measurement was 26 829 MB. | — | tag + changelog |
| **0.5.3** | 2026-10-30 | Running the checks no longer mutates live state: `src/ragraf/paths.py` became the single source of the state path, which seven modules had each built independently — pointing at the installation. | — | tag + changelog |
| **0.5.2** | 2026-10-30 | `Activate-RAGRAF.bat` with no arguments executed nothing and still printed `[OK] activation finished` — an `else` bound to the inner `if`. Fixed. | — | tag + changelog |
| **0.5.1** | 2026-10-30 | Activation kit and trusted key: `enterprise/activation/` ships `activate_ragraf.py`, `Activate-RAGRAF.bat`, `Activate-RAGRAF.ps1`, `ACTIVATION.md`; the product reads an Ed25519-signed licence file and checks the signer against a trusted public key. | — | tag + changelog |
| **0.5.0** | 2026-10-29 | Document layer: a document as a node of the index rather than text beside it. The content decides the reader, not the extension — `OLE`, `zip`, `RTF`, `HTML` families, with every substitution named in the provenance. | — | tag + changelog |
| **0.4.1** | 2026-10-28 | `tools/registry_line.py`: the registry line and index sizes are written by a generator, with three outcomes — matched (silence), behind (warning with the date), wrong (error); `--write` rewrites exactly three pieces across six files. | — | tag + changelog |
| **0.4.0** | 2026-10-26 | Secret broker written rather than promised: `src/ragraf/broker.py` plus two operations — `broker_issue` (a lease on a value, with term, handler and reason) and `broker_rotate` (scheduled rotation); 44 check properties. | — | tag + changelog |
| **0.3.1** | 2026-10-26 | One closed distribution instead of two: moving from Pro to Enterprise needs no install, Pro stays a licence level inside Enterprise, and there is one manifest (`tools/release/manifest-enterprise.toml`). | — | tag + changelog |
| **0.3.0** | 2026-10-25 | The edition boundary became a code boundary: `sso.py`, `siem.py`, `attest.py`, `license_offline.py`, `shared_index.py` and their checks are excluded from the Community build by manifest, so the boundary holds by absent files rather than by a rights check; the quality loop moved to `src/ragraf/quality_loop.py`. | — | published |
| **0.2.1** | 2026-10-24 | The documentation site navigation now names the pages that are actually shipped: the previous `nav` had 20 entries, 17 of them pointing at files the release does not contain. | — | tag + changelog |
| **0.2.0** | 2026-10-24 | The version is declared once, in `src/ragraf/__init__.py` (`__version__`); `pyproject.toml` reads it through `dynamic = ["version"]`, so the package metadata can no longer drift from the code. | — | tag + changelog |
| **0.1.0** | 2026-10-12 | First public release — installer, README, anonymised tree (`df7c1be`): 22 facade operations, 23 MCP tools, three SQLite stores (graph / lexvec / control), immutable revisions with an append-only drift ledger, checksum guard with auto-reindex; tree-sitter AST over 16 languages; optional Joern CPG layer with a `degraded` mode. | 22 ops · 23 MCP tools · 16 languages | tag + changelog |

**Only v0.3.0, v0.10.0 and v0.11.0 have a published GitHub release.** Everything else in this table — v0.1.0–v0.4.1, the v0.5.x line, v0.6 through v0.9.0 — exists as a git tag plus a `CHANGELOG.md` entry, and is installed the same way. A missing release page is not a missing version.

The changelog digest also carries a block headed "Unreleased" describing the operation-signature pin (stage X6, 2026-11-09). It is not counted as a separate release here: it bears the same date as 0.9.0, whose entry already lists signature pinning among its six stages.

---

## What is open now

Three things, and only these three are supported by the sources behind this page.

### 1. The operation-signature pin needs a human on a live corpus

The 2026-10 plan is described in the 0.10.0 entry as eight blocks closed and **one partial** — the pin on a live corpus remains a human confirmation. The mechanism itself shipped: `contract-pin` (Enterprise) takes a canonical hash of an operation's description — name, parameters with defaults, response keys — from `surface`, and records an `observed_hash` on every call. What is deliberately absent is automatic approval: a person places the pin with `contract_pin_approve`, and nothing confirms itself.

**What it means for you:** you can pin a signature and see drift against it, but on a live corpus the pin is not in place until someone approves it. The capability is not a background guard.
**Where to check:** the 0.10.0 entry in `CHANGELOG.md`, and `contract-pin` in [Editions and Licensing](15-Editions-and-Licensing).

### 2. Parsing is sequential in the shipped code

Tree-sitter parsing runs one file at a time. The documented "parallel parse (8 cores/16 threads)" is a target, not behaviour — [Architecture](03-Architecture) says so in the performance table, and [Benchmarks and Limits](11-Benchmarks-and-Limits) records it again as a known ceiling. The plan item behind it is `R-PERF-1`, a parallel AST stage over a process pool, with determinism kept by sorted batch order and content-hash IDs.

**What it means for you:** full indexing time scales with core count only in the documentation. The measured end-to-end figures — 71 s on a 323-file corpus including CPG — are wall-clock on the current sequential stage, so a larger corpus costs more than the per-file numbers suggest.
**Where to check:** [Architecture § Performance contract](03-Architecture#performance-contract-nfr-4-and-reality), the ceilings row in [Benchmarks and Limits](11-Benchmarks-and-Limits), and `R-PERF-1` in the archived plan below.

### 3. Documentation that quotes older counts

Two things were true in October and are not any more, and saying so is the point of this section.

The repository's own `ROADMAP.md` used to list "Tag `v0.1.0`" and "add `CHANGELOG.md`" as P0 release blockers, eighteen releases after both were done. It now opens with a status block for 0.10.0 and a table of six items marked closed, each with the artefact in the tree that proves it and the command that re-checks it. One item of that plan is still open and is marked as such: `R-REL-1`, references to tooling that the public tree does not ship.

The wiki's [CLI Reference](05-CLI-Reference) used to carry "14 subcommands, 39 `query` operation names" from 2026-10-16. It now carries the measured surface: 26 subcommands and 72 `query` names, with the difference between 79 operations and 74 names explained in the page itself.

What remains is deliberate: the archived plan below keeps the October counts (**38 / 40 / 39**) because the plan is quoted as it stood, and rewriting it would destroy the record of what was asked for.

**What it means for you:** the counts to quote are the ones on this page and on the Operations Reference — 79 operations, 86 tools, 26 subcommands, 74 `query` names, 20 capabilities — and they describe the current work tree (0.10.0 plus unreleased changes). The released 0.10.0 has 76 and 83.
**Where to check:** `python tools/surface_counts.py` in the repository prints all of them from the code; the identifiers behind the October figures are in `R-DOC-1` of the archived plan below.

**Out of scope for this page:** this is a restructure, not a re-audit. Other items in the 2026-10 plan may well be open as well — nothing here claims they are closed. Re-scoring the plan against 0.10.0 is a separate piece of work.

---

## How planning works

Identifiers are stable and are referenced from outside this page — the wiki links to them, the issue tracker cites them, and the repository plan carries the same list. That is why the 2026-10 text is preserved rather than rewritten with new numbering: an identifier that changes its meaning when it moves is not an identifier.

The live item list is not on this page. It is `ROADMAP.md` and `docs/plans/` in the repository, and it moves with the code. When the two disagree, the repository wins; this page is expected to lag by one revision and says so above rather than pretending otherwise.

Architecture-level conversations belong in issues before they become patches — see [Contributing](13-Contributing).

---

## Archived plan — 2026-10 revision

The priorities and effort marks in this list are historical: they describe the code as it stood in 2026-10, before the 0.4–0.10 line, and have not been re-scored since.

<details>
<summary>53 items, prioritised before the 0.4–0.10 line</summary>

> Every item was derived from the 2026-10 production revision of the codebase (defect register: `docs/DEFECTS.md`). IDs are stable — the wiki, defect register and issue tracker reference them (`R-SEC-1`, `R-PERF-1`, …).
>
> **Priority:** 🔴 P0 — release blocker · 🟠 P1 — next release · 🟡 P2 — planned · ⚪ P3 — backlog/vision.
> **Effort:** S ≤ 1 day · M ≤ 1 week · L > 1 week.

---

## A. Release & repository hygiene

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-REL-1** | 🔴 P0 | M | **Close all 50 dead references**: publish the safe subset of referenced tools/tests (`check_admin.py`, `measure_safe_excludes.py`, `test_dedupe.py`, `test_mcp.py`, `bench_corpus.py`, …) as portable synthetic-fixture versions; excise or annotate the rest; remove the `AGENTS.md` row from the README doc table or ship a public `AGENTS.md`/`CONTRIBUTING.md` | A-01…A-04, B-07 |
| **R-REL-2** | 🔴 P0 | S | **Tag `v0.1.0`** + GitHub Release with notes generated from this roadmap's P0 list; add `CHANGELOG.md` (Keep-a-Changelog); single-source the version (`importlib.metadata` fallback pattern) | G-02 |
| **R-REL-3** | 🔴 P0 | S | **Publish the EN documentation tree** (this translation pass): README.md (EN primary) + README.ru.md (original), renumbered `docs/` without holes, `ROADMAP.md`, `CONTRIBUTING.md`, `SECURITY.md`, issue/PR templates | B-08, G-04 |
| **R-DOC-1** | 🟠 P1 | S | Sync all doc counts to code: **38 facade ops / 40 MCP tools / 39 CLI query ops** everywhere. Re-measured 2026-10-16: `README.md` and `README.ru.md` (new «By the numbers» / «Проект в числах» section), `docs/implementation/INTEGRATION.md`, `docs/architecture/ARCHITECTURE.md` §7, `SPECIFICATION.md`, `ACCEPTANCE.md`, `TZ.md`, the article, the `ragraf-core` skill pages (EN + RU), the wiki, and the `facade.py` / `mcp_server.py` docstrings were synced. Still to do: `vec_chunk` DDL framing, JDK 21 wording in historical documents | B-01, B-04, B-05, I-01 |
| **R-DOC-2** | 🟡 P2 | M | **Generate the operation reference from code**: docstring/schema harvest → `docs/operations.json` → rendered tables in README/wiki; CI fails on doc↔code drift (the project's own principle: facts, not memory) | B-01 permanently |
| **R-DOC-3** | 🟡 P2 | S | `docs/README.md` index page + per-document «status» header (normative / historical / study), so a snapshot document like CPG_INTEGRATION §7 can't be mistaken for current state | B-06 |

## B. Security

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-SEC-1** | 🔴 P0 | M | **Admin panel hardening**: `Host`/`Origin` allow-list (kills DNS rebinding); remove `GET /api/token` auto-handout → operator pastes the console token once (`sessionStorage`) or one-time pairing code; optional `RAGRAF_ADMIN_TOKEN`/`--token-file` for scripts; document the threat model honestly | C-01 |
| **R-SEC-2** | 🟠 P1 | S | **Remove the MCP substring filter** («return », «match (», …): FT-15 is structurally guaranteed (no query endpoint exists); the filter only false-rejects legitimate searches. Keep a negative test proving query-shaped input can't reach any executor | C-02 |
| **R-SEC-3** | 🟠 P1 | S | **Atomic + backed-up writes**: `util.write_json` → temp file + `os.replace` (atomic on NTFS/POSIX); timestamped `.bak` for global `settings.json` and `catalog.json` (project configs already backed up) | C-03, E-06 |
| **R-SEC-4** | 🟡 P2 | M | **Joern .bat launch without `shell=True`**: `cmd.exe /c` with list-form args or direct JVM invocation; correct cmd-metachar escaping; tests with hostile paths (`A&B`, `100%`, quotes, cyrillic) | C-04 |
| **R-SEC-5** | ⚪ P3 | S | Telemetry privacy flag: `arg_digest` hash-only mode for sensitive environments (current 60-char plaintext digest is local-only but the docstring overstates protection) | C-05 |
| **R-SEC-6** | ⚪ P3 | M | Secret-scanner integration for corpora: warn (never store) when a file matching secret patterns *isn't* in `secrets_exclude` — extends NFR-3 from «we don't index secrets» to «we help you not miss them» | new |

## C. Core correctness

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-CORE-1** | 🟠 P1 | M | **Case-insensitive glob matching on Windows** (`re.IGNORECASE` when `os.name == 'nt'`, or casefold both sides): exclusions/secret masks must catch `src/Cache/` and `*.PEM` on the product's primary platform; portable tests for both behaviors | E-01 |
| **R-CORE-2** | 🟠 P1 | S | **PHP discovery without author's paths**: `RAGRAF_PHP_BIN` env → config `cpg.php_bin` → `shutil.which("php")`; delete hardcoded `C:/tools/php85` fallbacks | E-02 |
| **R-CORE-3** | 🟡 P2 | S | **Honest schema migration state**: bump `schema_version` only when all ALTERs applied; per-migration markers; surface «migration pending» in `index_status` | E-03 |
| **R-CORE-4** | 🟡 P2 | M | **MCP protocol hygiene**: no replies to notifications (JSON-RPC MUST NOT); protocol-version negotiation against `2025-03-26`/`2025-06-18`; structuredContent for tool results | E-04 |
| **R-CORE-5** | ⚪ P3 | S | Carry the docblock parameter contract (`array_shape`) into `code` answers, not only `symbol` | article §13.2 |
| **R-CORE-6** | 🟡 P2 | M | **Swallowed-exception ring buffer**: route the ~10 `except: pass` sites through `util.swallow(exc, ctx)`; expose «last swallowed errors» in `selftest --json`/`index_status` — keeps behavior, removes blindness | F-01 |

## D. Performance

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-PERF-1** | 🟠 P1 | L | **Parallel AST stage** (`ProcessPoolExecutor` over files; tree-sitter parsing is embarrassingly parallel): delivers the documented «8 cores/16 threads» claim; target ≥3× on 8-core for 10 K+ file corpora; keeps determinism (sorted batch order, content-hash IDs) | B-03 |
| **R-PERF-2** | 🟡 P2 | M | **Incremental CPG narrowing**: rebuild Joern only over changed files + their known callers when edits < threshold (architecture open question №1 — decided by measurement, gate: recall must not drop vs full rebuild on the M2 protocol) | ARCH §16.1 |
| **R-PERF-3** | 🟠 P1 | S | **Query-embedding LRU cache** (content-hash keyed, per model): hybrid search drops from ~1 s to FTS5-speed on repeated/similar queries — the measured 1000× outlier vs other ops | article §8.5 |
| **R-PERF-4** | ⚪ P3 | M | Normalize vectors at write time (keep exact-cosine read path for old revisions); re-measure M1/M4 before/after | article §13.2 |
| **R-PERF-5** | ⚪ P3 | L | ANN threshold study: `search` latency at 100 K/300 K/500 K chunks; pre-decide the `qdrant-client` file-mode migration behind `store.vec` (the isolation is already architectural) | ARCH §16.3 |

## E. CPG layer

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-CPG-1** | 🟠 P1 | S | **Publish the Joern layer's reproducible install** (done in this revision's refactored `install-joern.ps1 -Download` with SHA-256 pinning) + document the `php` precondition prominently in README install section | D-13 |
| **R-CPG-2** | 🟡 P2 | L | **Merge CFG/DFG into the graph** (444 K + 930 K edges already extracted, only calls merged today) → true PDG `slice` and a `flow` operation (FT-43 exists in the spec, unimplemented in the shipped facade) | article §13.2, spec FT-43 |
| **R-CPG-3** | ⚪ P3 | L | Taint-analysis experiments on the merged DFG (source→sink reachability with evidence) — explicitly out of release-1 scope, but the data is one merge away; keeps P3's «no vulnerability scanner» promise until measured | TZ §2.2 |
| **R-CPG-4** | 🟡 P2 | M | Localize the «next on empty iterator» export failure (cpg.bin built, export exit 1): reproduce on a fixture, capture Joern stderr into the stage reason | repair.md §3 |

## F. Packaging & dependencies

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-PKG-1** | 🟠 P1 | S | **Declare the GPU extra**: `[project.optional-dependencies] gpu = [torch, sentence-transformers]` (~2.5 GB, documented) so `pip install ragraf[gpu]` is the sanctioned path; `test_graph_algo.py` then has a supported environment | E-05 |
| **R-PKG-2** | 🟡 P2 | S | **Lock & check**: generate `requirements.txt` from `pyproject.toml` (pip-compile) or reduce it to a pointer; optional `requirements.lock` with hashes for offline/corporate installs; a `ragraf versions` command (closes the promise requirements.txt makes) | G-03, B-09 |
| **R-PKG-3** | ⚪ P3 | S | `py.typed` + minimal mypy config; the codebase is fully annotated — publish that fact | G-07 |
| **R-INST-3** | 🟡 P2 | M | **Offline install mode**: `-Wheelhouse <dir>` for air-gapped environments (wheels pre-fetched), pairs with R-PKG-2's hash lock | installer notes §5 |

## G. Testing & CI

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-CI-1** | 🔴 P0 | M | **GitHub Actions**: `windows-latest` + `ubuntu-latest`, Python 3.13/3.14 matrix — syntax + BOM/CRLF lint, doctrine checker, 6 portable suites, `pip install -e .` smoke, `ragraf --version`, installer dry-run with `-SummaryJson`, PSScriptAnalyzer with the shipped settings. A product whose pitch is verifiability must verify itself on every commit | G-01 |
| **R-T1** | 🟠 P1 | M | **MCP protocol suite** (shipped replacement for the referenced `test_mcp.py`): handshake, tools/list shape (**40** tools at the measured revision, 3 resources + 2 prompts), envelope fields, notification silence (after R-CORE-4), error codes | H-01 |
| **R-T2** | 🟠 P1 | M | **Admin server suite**: endpoints, token gate, validation rejections, backup creation on project-settings write, Host-check (after R-SEC-1) | H-01 |
| **R-T3** | 🟡 P2 | M | **Pester suite for installers** with mocked process invocation: argument construction, timeout path, exit-code matrix, summary JSON schema | D-17 |
| **R-T4** | 🟠 P1 | S | **Glob-case tests** on both platforms (fixtures with `Cache/` vs `cache/`) — gate for R-CORE-1 | E-01 |
| **R-T5** | 🟡 P2 | M | **Unified runner** `tools/run_tests.py`: discover `tests/test_*.py`, subprocess each, aggregate counts, non-zero exit on any failure, `--json` report; no pytest migration required (respects the standalone-script design) | F-04, operations.md §5 |

## H. UX, i18n & docs

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-I18N-1** | 🟠 P1 | L | **EN pass over product strings**: CLI messages, envelope `limits`/reasons, admin UI (`PAGE_HTML`, `app.js` labels), MCP tool descriptions; minimal message catalog (no framework), RU kept as a locale. The installer's bilingual text-fallbacks then retire | E-08, I-02, D-03 tail |
| **R-CLI-2** | 🟠 P1 | S | **`catalog --json`** (+ `status --json` already exists): removes the installer's regex-over-text fallback entirely | D-04 |
| **R-UX-1** | 🟡 P2 | S | `ragraf doctor`: one command printing environment + corpus + capability + last swallowed errors (R-CORE-6) + guard/lock state — the «paste this into the issue» command | new |
| **R-UX-2** | ⚪ P3 | M | `repo_map` budget in **tokens** (tiktoken is already a dependency) or rename the contract field to `budget_chars` consistently | E-09 |
| **R-PORT-1** | 🟡 P2 | M | **Verify Linux/macOS**: CI matrix (R-CI-1) + POSIX fixes (`ragraf.ps1` separator done; `joern` launcher candidates; activation hints done) → upgrade README from «not verified» to «supported (CI-verified)» | F-02 |

## I. Evidence & metrics (the project's soul)

| ID | P | Effort | Item | Closes |
|---|---|---|---|---|
| **R-EVID-1** | 🟠 P1 | L | **Live agent A/B**: the same 10–20 edit tasks (not navigation) run by a real agent with and without the index; protocol per ACCEPTANCE.md (fixed tasks, artifacts, both numbers published even if unfavorable). The article names this «the next level of evidence, more important than any optimization» — it stays the top research item | article §14 |
| **R-EVID-2** | 🟡 P2 | M | **Quality indicators in `index_status`**: vector-norm distribution, chunk-size histogram, signature-truncation count, coverage deltas (the admin panel computes them already — expose via the operation so agents/CI see them without the panel) | article §14.2 |
| **R-EVID-3** | 🟡 P2 | M | **Ship a public benchmark harness**: portable `bench_corpus.py` replacement on synthetic fixtures + the `bench/tasks.yaml` schema, so any user can reproduce M1/M3-style numbers on their own corpus | A-02, doctrine rule 7 |
| **R-EVID-4** | ⚪ P3 | L | Extend M5 (freshness incidents) to multi-session agent runs; publish the incident ledger format as a small standard — no literature measures memory degradation over time; RAGRAF owns this metric | ACCEPTANCE §8 |

## J. Long-range vision (⚪ P3, discussion welcome)

| ID | Item |
|---|---|
| **R-VIS-1** | **Second language depth**: bring one non-PHP language (Python or C#) to PHP-level verification (CPG frontend exists for both in Joern: `pysrc`, `csharp2cpg`) — the spec's release-2 promise |
| **R-VIS-2** | **Cross-corpus mode**: several repos in one answer space (microservices): separate `.ragraf/` per repo + a join layer over `catalog` — without violating per-corpus immutability |
| **R-VIS-3** | **LSP bridge**: expose `symbol`/`references` as an LSP server so humans get the same verified facts in-IDE that agents get over MCP |
| **R-VIS-4** | **Write-path**: `write_check` plans → generated migration skeletons with schema-diff evidence (still «RAGRAF answers, agent edits» — the answer just gets richer) |
| **R-VIS-5** | **Confidence calibration as a service**: `calibrate` currently needs manual samples; semi-automate from git history (co-change vs edge presence), publishing calibration artifacts per corpus |
| **R-VIS-6** | **Connectors to external systems** — removed from the licence subject on **2026-10-26** (it was a promise, not code: no launch contract, no external system to prove behaviour on). Returns only together with a launch contract (endpoint, permissions, retries) **and** a live external system on which the behaviour is demonstrated. Reserved operations: `connector_list`, `connector_run` (`src/ragraf/edition_baseline.json` → `roadmap`) |
| **R-VIS-7** | **Fleet management** — removed from the licence subject on **2026-10-26** (there is no settings-delivery channel and no fleet of registered installs to manage). Returns only together with a signed settings-delivery channel **and** a fleet of registered installs. Reserved operations: `fleet_status`, `fleet_apply` (`src/ragraf/edition_baseline.json` → `roadmap`) |

---

## Sequencing suggestion

```
v0.1.0 (release blocker set):  R-REL-1/2/3 · R-SEC-1 · R-CI-1
v0.2.0 (correctness+speed):    R-CORE-1/2 · R-SEC-2/3 · R-PERF-1/3 · R-CLI-2 · R-PKG-1 · R-T1/T2/T4
v0.3.0 (depth):                R-CPG-2/4 · R-CORE-4/6 · R-I18N-1 · R-EVID-1/2 · R-T5 · R-PORT-1
v0.4.0+ (vision):              R-PERF-2/5 · R-CPG-3 · R-VIS-*
```

**Operating principle for this roadmap:** every item either closes a measured defect, fulfills a documented-but-unimplemented promise, or produces a new measurement. No item exists because it is fashionable.

---

*The roadmap is a living document: proposals are discussed in issues (see [Contributing](13-Contributing) — architecture conversations before large patches).*

</details>
