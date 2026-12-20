# 39 · Entity Descriptions — what a fact is, not only its kind

> Slice 1 of idea `rich-entity-relation-extraction` (20.12.2026). Document-graph
> extraction `docgraph_extract`. Document
> `docs/03_implementation/DOCGRAPH-EXTRACT.md` §9.

## Why

The document layer stored entities as `{name, kind, quote}` and relations as
`{from, to, kind, quote}`: a fact said WHAT kind of thing it is, not what it
means. A graph with descriptions is what global questions read.

## What changed

- **Prompt**: the extraction answer now has an optional `description` on every
  entity and relation — a one-sentence retelling (up to 200 chars) in the
  model's own words. `quote` stays a mandatory verbatim substring of the chunk:
  a description never rescues a fact without a citation (`quote_not_in_chunk`).
- **Schema**: additive columns `entity.description` and
  `entity_relation.description` (`TEXT NOT NULL DEFAULT ''`), with a catch-up
  migration in `docgraph.ensure_schema` (`PRAGMA table_info` + `ALTER TABLE`),
  same idiom as `facts.py`.
- **Normalisation**: whitespace collapsed, capped at 240 chars
  (`MAX_DESCRIPTION`); a non-string (number, null) gives an empty description
  and the fact still lands; the first non-empty description per fact wins
  deterministically (chunk order).
- **Reads**: `duallevel.facts_of_chunks` (the global level of
  `doc_search_levels`) returns `description` on entities and relations and
  falls back to a legacy SELECT on a database without the column (empty
  description, no exception).
- **Stats**: `described_entities` / `described_relations` — how many facts got
  a description.
- **Prompt version**: default `llm_prompt_version` bumped `docgraph-v1` →
  `docgraph-v2`; it is part of the layer fingerprint and cache key, so old
  cached answers are not reused.

## Boundaries

- Gleaning (repeat passes), kind typing, description summarisation, LLM
  merging of duplicates and the code layer (symbol descriptions) remain in
  the card's remainder.
- A description is a retelling, NOT a quote: it is not required to be a
  substring of the chunk. Citation discipline lives in `quote` and did not
  relax.

## Checks

`tests/test_docgraph_extract.py` 50/50 (19 new properties: stored
descriptions, stats, skipped run keeps them, bait without quote, number
description → empty, 500-char description → 240, catch-up migration, legacy
read without the column, default prompt version). `test_docgraph_foundation`
78/78, `test_docgraph_ops` 63/63, `test_docgraph_search` 81/81,
`test_docgraph_themes` 40/40. Base table 0.21.0 not worse: C# 10/10 (@1 7
@3 9 @5 10, rank 1.6), A/B properties hold, RAGRAF auto 7/10, code 8/10.
Surface unchanged (114/121/28/33, fingerprint `1bfaad2e8393`).
