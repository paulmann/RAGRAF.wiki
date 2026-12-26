# RAGRAF Wiki

> **A graph-and-vector knowledge base of code for LLM agents.**
> Facts with `file:line` instead of blind grep — and an index that *knows when it is stale*.

[![Python 3.13+](https://img.shields.io/badge/python-3.13%2B-blue?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![PowerShell 7.6+](https://img.shields.io/badge/PowerShell-7.6%2B-5391FE?logo=powershell&logoColor=white)](https://aka.ms/pwsh)
[![License: BUSL-1.1](https://img.shields.io/badge/license-BUSL--1.1-blue.svg)](https://github.com/paulmann/RAGRAF/blob/main/LICENSE)
[![MCP tools](https://img.shields.io/badge/MCP-126%20tools-8A2BE2)](06-MCP-Integration)
[![Facade ops](https://img.shields.io/badge/facade-119%20operations-success)](04-Operations-Reference)
[![Version](https://img.shields.io/badge/version-0.35.0-informational)](https://github.com/paulmann/RAGRAF/releases)

> **What the counts describe.** The figures on this wiki describe the release **0.35.0**: **119 operations**, **126 tools**, **28 subcommands**, **87 data formats** and **34 capabilities** (community, pro and enterprise; a Pro licence opens 19). Every one of them is read from the code by `tools/surface_gen.py`, and the surface fingerprint `ef63997a1f16` is the digest of the same measurement — if your build prints a different one, the tree is not this one. The fingerprint did not change from 0.13.0 to 0.13.18: the surface itself did not change, while the tests and the checks around it did.

> **New in 0.35.0 — four additions.**
> - **Answer budget.** Five read operations (`search`, `symbol`, `code`, `callers`, `live_read`) declare a token ceiling (`o200k_base`) and return `budget {limit, used, truncated, reason}`; over the ceiling the answer is cut as a ranked prefix, never in the middle; `--full` lifts the ceiling; ceilings come from measurement — see [54 · Answer Budget](54-Answer-Budget).

> **Also ready (after 0.35.0).** Graph gate: `route_question` classifies the question by rule — `single_fact` (graph not called, `graph_skipped` reason «single fact, chain length 0», flat search), `chain` (walk the call graph up to 3 hops from `entity`, path length and nodes named), `summary` (communities/repo_map channel, no edge walk) — see [55 · Graph Gate](55-Graph-Gate).

> **Also ready (after 0.35.0).** Fact observations: the fact memory counts **N** independent observations of a statement (`fact_observe`: N += 1, version += 1, value unchanged; append-only `fact_observation` log; history keeps N per version); N=1 is `single_observation` — one observation, a hypothesis, not a law — and a replace restarts N at 1 — see [56 · Fact Observations](56-Fact-Observations).

> **Also ready (after 0.35.0).** Input source journal: `usage_call.input_source` records what was read for a call — document paths from the answer, the envelope revision and `corpus_hash`, `sha256` from `graph.file` of that revision (25 docs / 4000 chars ceiling, `unresolved`, `truncated`); `Telemetry.summary` reports `input_source_calls` — see [57 · Input Source Journal](57-Input-Source-Journal).
> - **Visual-evidence crop.** `doc_crop` returns a PNG crop at the same document-layer address — a PDF page (around a found quote), an Excel sheet range (recorded cell bounds), a slide, a Word table; crop in `.ragraf/crops/`, Enterprise capability `visual-evidence` — see [53 · Visual Evidence Crop](53-Visual-Evidence-Crop).
> - **Answer cache bound to revision and build.** Key (op, args, rev_id, code_fingerprint); a hit returns the stored envelope byte-identically without model/search; reindex invalidates the cache; `cache {hit, key_rev, age_s, exact_only}` — see [52 · Answer Cache Rev Bound](52-Answer-Cache-Rev-Bound).
> - **Registry checked against the index.** `ensure` compares the registry entry with the actual graph revision and reports `catalog_mismatch` (never cancelling indexing); `catalog` shows last run date/trigger and `context` compares registry revision with disk — see [51 · Registry Index Consistency](51-Registry-Index-Consistency).

> **New in 0.34.0.** Retrieval metrics, outline passages, round 2 A/B follow-up — see [50 · Retrieval Metrics](50-Retrieval-Metrics), [49 · Passage from Outline](49-Passage-Outline).

> **New in 0.33.0.** A/B follow-up: 13 ideas from the MD.Viewer.Windows run, including skill/CLI help/telemetry sync, light corpus profile and size estimate, duplicate-name share by source, read-only freshness, pre-index excludes, isolated test gate sessions, and `ensure` fixes — see [46 · Ensure Missing Index](46-Ensure-Missing-Index), [47 · AB Journal V2](47-AB-Journal-V2), [48 · Ensure Entry Config](48-Ensure-Entry-Config).

> **New in 0.32.0.** Fact export and physical erasure, fact supersession, flaky vs regression — see [45 · Fact Export and Erase](45-Fact-Export-Erase), [44 · Fact Supersession](44-Fact-Supersession), [43 · Flaky vs Regression](43-Flaky-Classification).

> **New in 0.31.0.** Fact quality bench and answer scenario strata — see [42 · Fact Quality Bench](42-Fact-Quality-Bench), [41 · Answer Scenario Strata](41-Answer-Scenario-Strata).

> **New in 0.30.0.** Served-context journal and a cycle guard that sees other RAGRAF runs — see [40 · Served-Context Journal](40-Served-Context-Journal).

> **New in 0.29.0.** Multi-corpus hub, global community reports and entity descriptions — see [37 · Multi-Corpus Hub](37-Multi-Corpus-Hub), [38 · Communities Global](38-Communities-Global), [39 · Entity Descriptions](39-Entity-Descriptions).

> **New in 0.28.0.** Fact TTL classes and corpus inlets — see [35 · Fact TTL Classes](35-Fact-TTL-Classes), [36 · Code-Docs Inlets](36-Code-Docs-Split).

> **New in 0.27.0.** Fact recall ranking, graph ranking and term map auto-expansion — see [34 · Fact Recall Ranking](34-Fact-Recall-Ranking), [33 · Graph Ranking](33-Graph-Ranking), [32 · Term Map Auto](32-Term-Map-Auto).

> **New in 0.26.0.** Graph coverage, validator regressions and bench judge validation — see [31 · Graph Coverage](31-Graph-Coverage), [30 · Validator Regressions](30-Validator-Regressions), [29 · Bench Judge Validation](29-Judge-Validation).

> **New in 0.25.0.** Recheck before a write, a fact validity interval (`fact_asof`, `fact_timeline`), bench bootstrap intervals and the answer rubric — see [26 · Recheck Before a Write](26-Recheck-Before-Write), [27 · Fact Timeline](27-Fact-Timeline), [28 · Bench Bootstrap](28-Bench-Bootstrap), [29 · Answer Rubric](29-Answer-Rubric).

---

> **New measurement in 0.24.0.** The search rules were re-run on a foreign corpus (PHP, English-only sources, Russian questions): ordering and the file-class weight transfer, the term channel does not — see [24 · Rule Transfer](24-Rule-Transfer).

> **New in 0.24.0.** A fact now says where it came from: `fact_store` and `fact_recall` carry the source kind, reference, author and statement time, and a high-confidence record with no source is refused machine-readable — see [23 · Fact Provenance](23-Fact-Provenance).

> **New in 0.22.1.** Running from a checkout no longer produces a bare `ConfigError`: every entry point checks PyYAML first, re-runs itself under a working interpreter or exits with code 3 and the exact fix — see [21 · Interpreter & Dependencies](21-Interpreter-and-Dependencies).

## 🔌 Use it from Claude Code

```text
/plugin marketplace add paulmann/RAGRAF
/plugin install ragraf@ragraf
```

One command brings the MCP server, four hooks (session facts, task label, gate before file
search, per-task usage line), the `ragraf-core` skill and two slash commands. The plugin is
the **Community** edition: nothing to license, nothing leaves the machine. Details —
**[14 · Claude Code Plugin](14-Claude-Code-Plugin)**.

## Start here

<table>
<tr>
<td width="50%" valign="top">

### 🚀 New to RAGRAF?

1. **[Problem Statement](01-Problem-Statement)** — why an agent with `rg` is not enough, with measurements
2. **[Getting Started](02-Getting-Started)** — install in 5 minutes, first query in 10
3. **[Architecture](03-Architecture)** — three SQLite stores, immutability, drift ledger
4. **[TypeScript, JavaScript and Astro](TypeScript-and-Astro)** — what counts as a fact: symbols, import binding, `dead_code` honesty

</td>
<td width="50%" valign="top">

### 🔧 Using it daily?

1. **[Operations Reference](04-Operations-Reference)** — all 87 operations + the answer envelope
2. **[CLI Reference](05-CLI-Reference)** — every command and flag
3. **[MCP Integration](06-MCP-Integration)** — attach RAGRAF to your agent
4. **[Claude Code plugin](14-Claude-Code-Plugin)** — one-command install: MCP, hooks, skill, commands
5. **[Troubleshooting](10-Troubleshooting)** — recovery recipes

</td>
</tr>
<tr>
<td valign="top">

### 📚 Reference

- **[Configuration](07-Configuration)** — corpus config, exclusions, secrets
- **[CPG & Joern Layer](08-CPG-Joern-Layer)** — optional interprocedural graph
- **[Admin Panel](09-Admin-Panel)** — local web dashboard
- **[Editions & Licensing](15-Editions-and-Licensing)** — Community, Pro, Enterprise: what a licence opens
- **[Pricing & Billing](Pricing-and-Billing)** — levels and periods, invoice, activation key
- **[Portal](Portal)** — your invoices and the activation key, sign-in by e-mail
- **[Benchmarks & Limits](11-Benchmarks-and-Limits)** — what was measured, what was not

</td>
<td valign="top">

### 🤝 Project

- **[FAQ](12-FAQ)** — short answers to common questions
- **[Contributing](13-Contributing)** — defect reports, conventions, doctrine checker
- **[ROADMAP](ROADMAP)** — where the product is going
- **[Report a defect](https://github.com/paulmann/RAGRAF/issues/new?template=defect-report.yml)** — the project's defect register itself is not published in the repository; the issue form is the public channel

</td>
</tr>
</table>

---

## What RAGRAF is, in one paragraph

An LLM agent modifying an existing codebase burns most of its context on **navigation**: where is this defined, who calls it, what breaks if I change it. RAGRAF indexes the repository once (tree-sitter graph + FTS5 lexicon + local vectors, all in SQLite) and then answers those questions through **87 fixed operations** — every fact carrying a `path:line` reference, a provenance mark (`stated` vs `derived`), and a freshness state. When the code moves ahead of the index, RAGRAF knows: the drift ledger marks affected facts `stale`, and the guard can reindex automatically. No graph query language is exposed — by design, backed by measurements ([LLMxCPG, USENIX Sec '25](https://www.usenix.org/conference/usenixsecurity25): base models write valid CPGQL in 19–132 cases out of 1278).

## The headline numbers

Measured on a real PHP portal (14 navigation tasks, artifacts in [`bench/results/`](https://github.com/paulmann/RAGRAF/tree/main/bench/results)):

| Metric | Without index | With index |
|---|---|---|
| Tool calls per task | 2.0–3.1 | **1.0** |
| Files read in full | 14 | **0** |
| First-query target hit | — | **92%** |
| Facts with `file:line` | — | **100%** |
| Defects found/prevented during one real feature | — | **16** (4 before code ran) |

<details>
<summary><b>Honesty corner — what these numbers are NOT</b></summary>

- The 2–3× call savings applies to **localization tasks**; in the read→edit→verify loop the count is roughly equal (the win there is correctness, not speed).
- The baseline (28 calls) was computed **in favor of rejecting the index**; the realistic estimate is 43.
- Token figures are **estimates** (4 chars/token, measured coefficient), not inference measurements.
- The sample is small: 14 tasks + one real development effort. Enough to see the difference, not enough for a statistical claim.
- A live «agent with index vs agent without» comparison is the next evidence level — not done yet (roadmap **R-EVID-1**).

Full limits: [Benchmarks & Limits](11-Benchmarks-and-Limits).
</details>

## System requirements (short)

| | |
|---|---|
| Python | **3.13+** (verified on 3.14) |
| OS | Windows + PowerShell 7.6 — verified; Linux/macOS — best-effort, unverified |
| Privileges | none (everything lives in the user profile) |
| Disk | ~2.5 GB for the environment; ~1 MB of index per 1–2 source files; +5–6 GB for the optional Joern layer |
| Network | PyPI at install; ~240 MB model at first vector indexing |

Details and the TLS-inspection caveat: [Getting Started](02-Getting-Started#requirements).

## Repository map

```
RAGRAF/
├─ src/ragraf/          the core: facade (87 ops), MCP server (94 tools), CLI,
│                       indexer, guard, drift ledger, three SQLite stores
├─ tools/               entry points: ragraf.py, ragraf-mcp.py, ragraf-admin.py
├─ scripts/             install.ps1 · install-joern.ps1 · ragraf.ps1
├─ docs/                architecture, specification, acceptance protocols,
│                       integration, CPG study, the article, the agent skill
├─ tests/               portable checks on synthetic fixtures (6 suites, 164 checks)
├─ bench/results/       measurement artifacts (M2, rev-0012 / rev-0025)
└─ examples/            corpus config template
```

---

*Wiki language: English (2026 production pass). The original Russian documentation is preserved in the repository history. Every number in this wiki is traceable to code (`file:line`) or to a shipped artifact.*
