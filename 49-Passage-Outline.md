# 49 · Passage from Outline — a section that fits is one passage

> Ready after **0.33.0** (idea `passage-from-outline`). Modules
> `src/ragraf/indexer.py`, `src/ragraf/extract/php_ast.py`,
> `src/ragraf/store.py`, `src/ragraf/lexvec.py`; check
> `tests/test_outline_passages.py` (47 properties).

## Why

A RAGRAF chunk is a parse unit (function, class) for code, but for Markdown,
JSON and documents it used to be either a per-paragraph document-layer node or
a length window: `README.md` became 166 tiny paragraph chunks, and a length
window cut a section in the middle and pointed the link into the middle of a
paragraph. The idea: a section that fits is one passage; a big section splits
between its subheadings; a bigger unit splits between lines. Each passage
carries two mandatory fields — an address (file and lines) and an importance
estimate.

## Rule

- **Markdown** (`reader="text"`, `.md`/`.markdown`): ATX headings `#`..`######`
  outside ```/~~~ fences build a section tree. A section that fits the section
  budget (`docchunk.BUDGETS["section"][0]` — 500 tokens → 2100 chars) and 120
  lines is one passage with address `path:start-end` (heading line included).
  A big section is split by subheadings; its own preamble is a passage when at
  least 3 lines, otherwise it is prepended to the first subheading passage
  (the address stays contiguous). A leaf larger than the limit is split into
  line windows; parts carry `part_of` (section address) and `heading_chain`.
- **JSON** (`.json`, valid single document, not JSONL): a document that fits
  is one passage; otherwise top-level members (object keys or array elements,
  found by a line scanner that respects strings, escapes and nesting) are
  passages; an oversized member is split into line windows. JSONL and invalid
  JSON keep the document-layer chunks.
- Other formats are unchanged (PDF/Office/HTML/logs/plain text, text windows in
  `_text_chunks`).

## Address and importance

- Address = file lines (`start_line..end_line`, 1-based);
  `chunk_id = stable_id("outline_doc", path, first, last)` is deterministic.
  The document layer stores the same passages (`document_chunk`:
  `kind="section"` for Markdown, `"record"` for JSON, `structure.heading_chain`
  /`level`/`key`, `provenance.reader`), so `doc_search`/`doc_get` resolve the
  address and `doc_validate` passes.
- Importance is a deterministic function of structure: Markdown heading level
  L: `1.0 − 0.15·(L−1)` (H1 1.0, H2 0.85, H3 0.7, H4 0.55, H5 0.4, H6 0.25),
  preamble/headingless 0.5; JSON top-level member 0.9 (its windows as well).
  It lives in `chunk_map.importance REAL` (DDL + catch-up migration
  `LexVecStore._migrate_doc_role`); code chunks and structureless windows keep
  NULL. `ChunkRec.importance: float | None = None`.

## Measured (24.12.2026)

§4a on this tree (CONBAT unchanged: C# 10/10, @1 7, @3 9, @5 10, rank 1.6;
A/B VER_label rank 1, DischargePolicy rank 1, invented 0): RAGRAF outline
passages — `mode=code` 8/10 (@3 5, @5 8, mean rank 3.25; base 0.21.0 8/10;
before this change on the same tree 7/10, R06 rose from 0 to rank 5);
`mode=auto` 6/10 (@5 4, mean 4.67) vs 6/10 before the change on the same
tree (mean 3.5): same found questions, R05/R07/R09 ranks dropped (bigger doc
passages rank higher); the auto shortfall vs base 7/10 predates this change
(measured without outline: 6/10). Passage budget tested at 1200 and 300
tokens — found questions the same; 500 is the section target minimum.

`tests/test_outline_passages.py` 47/47: small Markdown/JSON → one passage;
Markdown sections → addresses, label «H1 › H2 › H3», importance levels, line
coverage without gaps or duplicates; baits: `#` inside a fence is not a
heading, an H2 section does not swallow the next H2, preamble is kept, a big
leaf splits into windows inheriting importance; JSON members with key labels,
braces/commas inside strings and nesting do not move boundaries, array root
`[i]`, invalid JSON/JSONL/code language → windows; end-to-end `ensure` on a
temp project: `chunk_map` of the active revision has README.md as 3 section
passages (0.85), conf.json as 3 member passages (0.9), code chunks
`importance IS NULL`, `chunk_text` of a passage equals the file lines of its
range; old DB without the importance column is migrated idempotently.
Companions: `test_doc_layer` 32/0, `test_docgraph_search` 81/0,
`test_doc_layer_data` 38/0, `test_documents_index` 13/0, `test_doc_role_index`
16/0, `test_evidence_lines` 13/0.

Limits: Markdown outline uses ATX headings only (Setext headings fall back to
the headingless/window rule; reStructuredText and AsciiDoc keep document-layer
chunks); JSON splits by top-level members only (a big member is split by
lines); importance is an order-of-structure estimate, not measured usefulness,
and search ranking was not changed by it.
