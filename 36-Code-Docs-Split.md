# 36 · Code-Docs Inlets — a document edit no longer pays for the CPG rebuild

> Ready after **0.27.0** (idea `code-docs-split`, 9/10, Enterprise; shared
> modules `corpus.py` / `watch.py` — no new operations or tools, surface counts
> unchanged: 114 operations, 121 tools, 33 capabilities; fingerprint
> `cce7042dee62`). Module `src/ragraf/inlets.py`; document
> `docs/03_implementation/INLET-SPLIT.md`.

## Why

A corpus had one hash for everything: code with its graph and documents with
their text. The sum said "something changed" but not *what*: editing one
Markdown file looked like a code change. The guard chose the rebuild depth from
the drift journal, and **an empty journal meant "unknown"** — the safe answer
was the full rebuild with CPG. Measured on 13.12.2026: one document edit cost
the full CPG rebuild (1333 s) instead of the fast one (25–36 s).

## Two inlets

`inlets.py` splits the scanned files into two inlets by one rule — is the file
parsed by a tree (`config.is_parse_lang`, the same language set as the parser):
`code` for parsed languages, `docs` for everything else (md, json, yaml, toml,
text, documents). Each inlet's hash is computed with **the same formula** as
`corpus_hash` (`path\tsha256`, ordered by path): `inlet_hashes()["all"]` equals
`corpus_hash` byte for byte. `changed_inlets(expected, actual)` names the
diverged inlets in the fixed order `("code", "docs")`.

## Where the expected hashes come from

The `file` table of the active revision holds `(path, sha256)` for every
indexed file — the same set the scan sees (measured: rev-2000, 1178 rows, the
sum over the table equals `corpus_hash`). On a sum mismatch `watch.check`
derives the expected inlet hashes from that table and the actual ones from the
scan it has already made; the result goes into `Freshness.inlets_changed`
(`src/ragraf/watch.py:230`) and into the response envelope (`inlets_changed`),
and into the `ensure` notes.

## Decision

`watch.choose_mode(..., inlets_changed=...)` (`src/ragraf/watch.py:573`): when
only the `docs` inlet changed, the mode is `fast` (no CPG), the reason names
the inlet, `full_skipped="docs_only"`. This is stronger than the previous rule
by the drift journal: it does not depend on whether the journal has entries.
If the config changed (`config_hash`), the shortcut is not applied: a config
edit may change the file set or the languages.

| Situation | Behaviour |
|---|---|
| `file` table unreadable / empty | `inlets_changed = []` (unknown) → previous rule: doubt favours the full rebuild |
| `config_hash` changed | `inlets_changed` is not passed to the mode choice → previous thresholds |
| Code changed (or code and docs) | previous fast/full/interval thresholds |
| `inlets_changed` not passed (old callers) | behaviour unchanged |
| No changes (`changed=False`, `changes=0`) | `none`, even when `inlets_changed` is given |

## Checks

`tests/test_inlet_split.py` — 40 properties, 0 failures (temp corpus, catalog
patched): inlet of a path; `all == corpus_hash`, order independence, empty
inlet is the hash of the empty set; a doc edit changes `docs` and `all` but not
`code`, a code edit changes `code` but not `docs`; `changed_inlets` for doc-only,
code, both, none and unknown (`None`/empty); bait — empty drift journal plus an
index older than the interval: without `inlets_changed` `choose_mode` returns
`full` (the old behaviour), with `["docs"]` — `fast` and `docs_only`, with
`["code"]` — `full`, with no changes — `none`; end to end — a `.md` edit makes
`watch.check` reindex in `fast` mode with `inlets_changed=["docs"]`, a `.php`
edit reports `["code"]`. Previous suites: `test_threshold.py` 33/33,
`test_interval_budget.py` 10/10.

## Slice 2 (19.12.2026): hit provenance and visible inlets

- **Hit provenance names the inlet.** Every `search` hit carries `inlet` (`code`
  or `docs`, the same rule as the inlet hashes — `inlets.inlet_of`) and the
  envelope carries `inlet_mix` (hits per inlet), computed in one pass over the
  FINAL output (after `mode` filters and level additions). It is not a
  replacement for `material`: `material` is the format group, `inlet` is the
  hash partition — a `.json` file is `material=data` and `inlet=docs`.
- **`inlet_hashes` in `freshness`**: the full check reports `code`, `docs` and
  `all` (= `corpus_hash`) from the same scan; the fingerprint fast path does not
  compute them and the field is absent (not an empty decoy).
- **`inlets` in `index_status`**: `code`/`docs`/`all`, each `{files, hash}`,
  from the `file` table of the active revision; `all.hash == corpus_hash`.
  The status snapshot format version is 5 (`STATUS_SNAPSHOT_VERSION`) so a
  snapshot without the block is not served.
- Checks: `tests/test_inlet_split.py` — now 53 properties (inlet on hits,
  `inlet_mix` sums to the hit count, doc hit `docs`, code hit `code`; the
  `material` vs `inlet` bait on a `.json` path; `inlets` block vs the scan hashes).
- Still not done: see "What this layer does not do" below (two revisions and
  locks, documents-only pass without the AST walk, composite `index_rev`, RRF,
  migration, `global_map`/`duplicates`).

## What this layer does not do (the rest of the card)

- Two revisions and two locks: code and documents indexed in parallel,
  `callers`/`impact` answering while documents rebuild with the previous code
  revision. Reindex is still one per corpus and holds the corpus lock.
- A documents-ONLY pass without the AST walk: the fast mode still builds AST
  and lexicon for the whole corpus (measured 25–36 s ≤ 40 s, within acceptance,
  but not "documents only").
- Composite `index_rev` (`code:rev-N/docs:rev-M`) for every consumer (MCP,
  panel, registry, wiki, site). Hit provenance naming the inlet and the
  `inlets` block in `index_status` are done in slice 2.
- RRF merge of the two search channels keeping `doc_role_prior`.
- Migration of an existing `.ragraf`; `global_map` and `duplicates` over two
  sums.
