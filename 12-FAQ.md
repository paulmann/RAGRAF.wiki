# FAQ

*Short answers. Links go deep.*

---

### General

**What IS RAGRAF, in one sentence?**
A local, file-based (SQLite) knowledge index of a codebase that answers an agent's navigation/structure/schema questions through 76 fixed operations — every fact with `file:line`, provenance and freshness marks. → [Home](Home)

**Is it a RAG framework? A vector DB? An agent?**
No, no, no. Vectors are one supplementary layer (FTS5 lexicon + graph are primary, P5). It answers; the agent edits. → [Problem Statement §6](01-Problem-Statement#6-scope--what-ragraf-is-not)

**Why the name?**
RAG + GRAph + Facts: retrieval-augmented graph of verifiable facts. (The product judges itself by whether a fact can be checked, not by how it is named.)

**What does it cost to run?**
Zero services. Python 3.13+, ~2.5 GB environment, ~1 MB index per 1–2 source files, optional ~5–6 GB Joern layer, one 240 MB model download. No admin rights, no Docker, no DB server. → [Getting Started](02-Getting-Started#requirements)

**Which languages?**
16 tree-parsed (PHP, Python, JS, TS, Java, C#, C, C++, Ruby, Lua, Go, Perl, bash, PowerShell, CSS, HTML) + 11 text-attached (Markdown, SQL, YAML, JSON, TOML, INI, XML, RST, Rust, batch, text). PHP is the most battle-tested (the pilot); the CPG layer currently targets PHP via php2cpg. → [Configuration](07-Configuration#languages)

### Behavior

**Why no Cypher/CPGQL? Query languages are more flexible.**
Because base models write valid CPGQL in 19–132 cases out of 1278 (LLMxCPG, USENIX Sec '25). A flexible interface the caller cannot use correctly is an error generator. Fixed operations + `limits` in every answer beat expressiveness. → [Problem Statement §2](01-Problem-Statement#2-what-the-industry-data-says)

**The agent edited files. Does the index break?**
No. The index is immutable within a revision (P1). Edits accumulate in the append-only drift ledger; affected facts are marked `stale` in every answer; the guard can reindex automatically on thresholds (5/20 edits, 15 min). → [Architecture](03-Architecture#the-drift-ledger-why-the-index-doesnt-rot-silently)

**`slice` refuses with exit code 3. Broken?**
No — that's the contract. Exit 3 = «operation cannot run now» (CPG layer absent: `capability=degraded`). Empty result would be exit 0 + `found=false`. Install the Joern layer to unlock. → [CLI Reference](05-CLI-Reference#exit-codes-contract) · [CPG Layer](08-CPG-Joern-Layer)

**`selftest` is green. Are we good?**
`selftest` **always exits 0** — it's a report, not a gate. Read the 11 component checks (9 required + joern/java optional). → [Getting Started](02-Getting-Started#2-verify-the-environment)

**Answers say `provenance: derived`. Trust them?**
Separately: `stated` = analyzer-proven (confidence 1.0), `derived` = heuristic (0.30–0.60, calibratable). `impact --mode hard` gives proven-only. A conclusion on `derived` requires verification — that's rule №4 of the agent regimen. → [Operations Reference](04-Operations-Reference#provenance-stated-vs-derived)

**Why is `search` ~1 s when `symbol` is 0.7 ms?**
Hybrid search computes the query embedding per call (no cache yet — roadmap R-PERF-3). Everything structural is index-backed SQLite. → [Benchmarks](11-Benchmarks-and-Limits#the-seven-metrics)

**Where do secrets go?**
Nowhere. `secrets_exclude` files are never opened — not indexed, not chunked, not embedded, not logged. Config-value references index the *fact* of the reference, never values. Verified by pattern test M3-T2. → [Configuration](07-Configuration#secrets_exclude)

**Is my code uploaded anywhere?**
No. Everything is local: SQLite files in `<project>/.ragraf/`, model in `~/.ragraf/models`. The only network traffic is PyPI at install and the one-time model download (both avoidable: `-NoVectors`, offline wheels on the roadmap).

### Adoption

**How do I make my agent actually use it?**
Three moves: register the MCP server (config snippet in the docs), paste the ready `AGENTS.md` block (index-first regimen, forbidden list), and start sessions with `ragraf_index_status` + `ragraf_drift_report`. → [MCP Integration](06-MCP-Integration#4-ready-to-paste-agentsmd-block)

**What benefit should I expect?**
Localization tasks: ~2–3× fewer tool calls, 0 full-file reads, 92% first-query hit (measured, small sample). Edit loops: roughly call-neutral — the win is correctness (schema/permission defects caught before runtime: 4 prevented in one feature). Don't expect magic on «read → edit → verify». → [Benchmarks](11-Benchmarks-and-Limits)

**We have a huge monorepo. Will it scale?**
Indexed corpora: 123–392 files measured end-to-end; the design targets ≤15 min full index at 162 K lines (NFR-2) and holds (71 s at 323 files incl. CPG). Known ceilings: KNN scan without ANN above ~500 K chunks (migration threshold documented), sequential parsing (R-PERF-1), full CPG rebuild per reindex (Joern has no incremental mode). → [Architecture §Performance](03-Architecture#performance-contract-nfr-4-and-reality)

**Can I use it in CI?**
Yes: `install.ps1 -SummaryJson`, exit codes 0/1/2/3 with documented semantics, `--json` on every operation, `selftest --json`. A ready GitHub Actions workflow is in the release checklist deliverables. → [Contributing](13-Contributing#ci)

### Project

**Why is half the documentation about PHP?**
Release 1 was PHP-only by owner decision; the pilot corpora are PHP portals. The shipped product already parses 16 languages; PHP remains the deepest-verified path (it's where all 12 Joern surprises were found). → [CPG Layer](08-CPG-Joern-Layer)

**The docs reference files I can't find (`AGENTS.md`, `tests/test_mcp.py`, …).**
Known release defect (A-01…A-03 in the defect register): the public tree shipped with references to the author's private tooling. EN docs mark every such reference *(not shipped)*; publishing or excising them is roadmap R-REL-1. → [Report a defect](https://github.com/paulmann/RAGRAF/issues/new?template=defect-report.yml) (the register itself is not published)

**Three documents once quoted three different counts of operations. Which is right?**
The shipped code is right; the earlier figures were scopes and moments, not rivals. The specification froze **17** for release 1 and keeps that number as history; the shipped facade implements **76** `op_*`; MCP exposes **83** tools (thirteen tools stand on their own — `context`, `ensure`, `secret_delete`, `secret_grant`, `secret_list`, `secret_policy`, `secret_reveal`, `secret_revoke`, `secret_set`, `secret_show`, `task`, `usage`, `use_project`; six facade operations are not exposed as tools — `calibrate`, `gate`, `shared_index_publish`, `shared_index_query`, `shared_index_status`, `task_set`); the CLI `query` accepts **71** names (`OPS`). Re-measured 2026-11-10 against `src/ragraf/cli.py`; the reference at `/docs/operations/` on the documentation site is generated from the code.

**How do I report a bug so it gets taken seriously?**
The project's currency is a fact with a reference: reproducible command + output + revision + checksum. There's an issue template for exactly that. → [Contributing](13-Contributing)

**License?**
MIT. Joern/JDK (optional, separately installed) are Apache-2.0. Dependencies keep their own licenses (all MIT/Apache/BSD-family).

---

*Next: [Contributing →](13-Contributing)*
