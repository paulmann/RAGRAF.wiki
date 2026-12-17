# 34 · Fact Recall Ranking — FTS5, explicit order and a scored order

> Ready after **0.26.0** (idea `fact-recall-ranking`, 7/10, capability
> `memory-facts`, Pro). Module `src/ragraf/facts.py`; operations
> `fact_store`, `fact_replace`, `fact_recall`; no new operations or tools
> (surface counts unchanged: 114 operations, 121 tools, 33 capabilities).

## Why

`fact_recall` could only scroll fresh-first and filter by a `LIKE` substring.
There was no word index, no confidence floor, no importance, and no way to ask
"what was true on a date" through the same call. The new parameters keep the
old call untouched and add an explicit order and a score.

## What changed

**FTS5 index.** `fact_fts` (subject, predicate, object_value, `unicode61`)
lives in `control.sqlite` next to the facts
(`src/ragraf/facts.py:112` schema; migration at `:203`). It is written in the
same transaction as `store`/`replace`/`forget` (`_fts_write`,
`src/ragraf/facts.py:980`), and the catch-up migration fills active facts and
drops stale rows. The query builder (`src/ragraf/facts.py:1007`) turns words
into quoted prefixes joined by AND — FTS keywords and quotes are neutralised;
a query without letters falls back to the previous `LIKE`.

**Importance.** `importance INTEGER NOT NULL DEFAULT 5` on `fact` and
`fact_history`, integer 1..10, refusal `bad_importance` (`_check_importance`,
`src/ragraf/facts.py:965`). `fact_store` accepts it; `fact_replace` without it
keeps the previous value, like `ttl_days`.

**Recall parameters** (`src/ragraf/facts.py:623`, `:1195`):

| Parameter | Meaning |
|---|---|
| `order_by` | `updated` (default — previous format and `updated_at DESC, fact_id DESC`), `confidence`, `relevance`, `importance` |
| `min_confidence` | floor 0..1 (refusal `bad_confidence` outside) |
| `as_of` | facts valid at a moment via the temporal model (`_recall_asof`, `src/ragraf/facts.py:1115`): forgotten-later items stay with `deleted_later`, TTL-expired ones are not hidden — this is a slice of history |

**Score** (`RECALL_WEIGHTS`, `src/ragraf/facts.py:954`):
`0.5·relevance + 0.2·confidence + 0.2·recency + 0.1·importance/10`, where
`relevance` is normalised `−bm25` (top of the result = 1.0) and
`recency = exp(−age/30 days)`. With `order_by=relevance` each fact carries
`score` and the answer carries `weights`; ties break by `fact_id DESC`. A call
without the new parameters returns the previous keys unchanged.

## Boundaries

* No morphology in `unicode61`: `"версии"` does not find `"версия"` — only
  words and prefixes. This is a named boundary, not a defect.
* No vector channel: a volume threshold is not declared yet.
* Surface numbers did not change (0 new operations/tools; the three existing
  fact operations were extended, contract pins updated by the owner).
* The fingerprint of the surface moved to `3f98798c67f3` because the tool
  schemas changed.

## Checks

`tests/test_fact_recall_ranking.py` — 41 properties: default recall keeps its
format and order; FTS finds a word and a prefix but not a word form (bait);
sync across store/replace/forget; old-database migration sets importance and
fills/drops FTS rows; `min_confidence`, confidence/importance order, tie by
`fact_id DESC`; relevance score and weights, recency and importance weights;
FTS keywords quoted; punctuation query falls back to LIKE; importance survives
`replace` without the parameter; `as_of` sees the first version at 1500, the
second (deleted later) at 2500, nothing after closure; refusals `bad_order`,
`bad_confidence`, `bad_date`, `bad_importance`.
