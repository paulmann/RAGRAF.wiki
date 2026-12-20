# 38 · Communities in Global Search — subsystem reports next to the hits

> Slice 1 of idea `hierarchical-communities` (20.12.2026). Operation
> `communities` (capability `community-hierarchy`, enterprise). Document
> `docs/03_implementation/COMMUNITIES.md` §8.

## Why

For a global question ("how is the search layer built", "the architecture of
the subsystem") the router already named the plan `repo_map → communities →
search`, but the reports themselves were read only by an explicit
`communities` call: the agent got hits, not a subsystem summary.

## What changed

`search` classifies the question with the router rules (`routing.classify`);
when the mode is `global` the envelope carries a `communities_global` block —
up to three top-level community reports (`communities`, `paths` mode, level 2
of 3):

- order: number of query words matched in the title, summary and member paths
  (`matched_tokens`, `matched_members`), then community size, ties by
  `community_id`; words come from the query **and** from the glossary
  («поиск» → search);
- each report: `title`, `summary`, `basis`, `top`, `findings`,
  `members_sample`, plus the block's `level`, `communities`, `digest`;
- **hits and their order do not change** — the block is a separate envelope
  key (`extra`) and a line in `limits`.

The communities build (~260 ms) is cached on the facade per revision.

## Boundaries

- `community-hierarchy` is an enterprise capability: without it the block
  arrives with `available=false` and a reason in `limits`; hits are the same.
- `routing.py` is closed (absent from the Community build): with no module
  there is no block at all and the search response is byte-for-byte as before.
- Selection is `paths` mode (works on any corpus and invents nothing); `graph`
  is not part of the enrichment. No model is called — summaries are
  deterministic.
- Matching is a pointer, not a relevance verdict: on RAGRAF the largest mixed
  community (805 files) matches the most words and stays first; the `files`
  and `matched_members` numbers show it.

## Measured (20.12.2026, RAGRAF rev-2025)

| query | result |
|---|---|
| «как устроен слой поиска» | first call 1 654 ms (build included), `matched_tokens` = find, layer, query, search, stack; repeat 269 ms (cached) |
| «где определяется op_search» | 250 ms, no block (local mode) |
| literal in quotes | no block (naive mode) |

Levels in `paths`: 29 → 14 → 5 communities. Base table 0.21.0 not worse:
C# 10/10 (@1 7 @3 9 @5 10, rank 1.6), A/B properties hold, RAGRAF auto 7/10,
code 8/10.

## Checks

`tests/test_communities.py` 33/33 (section 8: five properties of
`rank_reports`); `tests/test_communities_global.py` 16/16 (global question gets
the block; local and naive do not; glossary words in `matched_tokens`; hits
identical with and without the block; edition denial → `available=false` with
a reason; one `build` per two global searches; no `routing.py` → unchanged
search). Surface unchanged: 114 operations, 121 tools, 28 subcommands, 33
capabilities, fingerprint `1bfaad2e8393`.
