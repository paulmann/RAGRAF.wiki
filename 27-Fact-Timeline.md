# 27 · Fact Timeline — what was true on a date

> Ready for the release after **0.24.0**. Operations `fact_asof` and
> `fact_timeline`, capability `memory-facts` (pro). Module `src/ragraf/facts.py`.

## Why

A fact could only say what is true **now**. Replacing a value moved the old one
to history, and forgetting closed it without a date: "what did we know on the
tenth?" and "when did this stop being true?" had no answer except replaying the
journal by hand. The document layer already answered that question with
intervals (`doc_asof`); the fact layer used a different vocabulary.

## The model — the same one as the document layer

An interval is half-open `[valid_from, valid_to)`; `valid_to = NULL` means still
valid. `fact` and `fact_history` get three additive columns — `valid_from`,
`valid_to`, `recorded_at` — and `fact_history` also keeps `reason`, the closure
reason (`src/ragraf/facts.py:110`, migration `src/ragraf/facts.py:171-195`).

| Event | Interval |
|---|---|
| `fact_store` | opened at the moment of writing: `valid_from = recorded_at = moment` |
| `fact_replace` | previous version closed at the moment of replacement, new one opened at the same moment (`src/ragraf/facts.py:434`) |
| `fact_forget` | interval closed at the moment of forgetting, reason kept in history (`src/ragraf/facts.py:512`) |
| migration | `valid_from` from `created_at`, forgotten rows closed at `updated_at`, history at `superseded_at` |

## Reading it

`fact_asof(at, namespace, subject, predicate, limit)` returns the versions whose
interval covered `at` — the active row and the history alike, because a value
replaced later was still the truth back then. `superseded_later` marks a
version replaced **after** `at`; `deleted_later` marks one forgotten after `at`
(`src/ragraf/facade.py:12360`). A moment is an epoch number or `YYYY-MM-DD`
(UTC midnight); an unparsed date is the refusal `bad_date`.

`fact_timeline(fact_id | namespace, subject, predicate)` lists the intervals and
closure reasons: `action` is `active`, `replaced` or `forgotten`, `reason` is
what the writer named when closing (`src/ragraf/facade.py:12397`).

## Boundaries

* Queries are by moment, not by interval-of-moments ("true between A and B").
* Nothing is predicted forward; a fact with `valid_to = NULL` is valid now, not
  promised for later.
* Dependencies and contradictions between facts are separate ideas; this layer
  only answers about time.

## Checks

`tests/test_fact_temporal.py` — 31 properties: store opens the interval,
replace closes the old version and opens a new one, forget closes with a reason,
history keeps intervals and reasons, `fact_asof` returns the old value before a
replacement, the new one after, the forgotten one with `deleted_later`, and
nothing before the fact existed; the closure moment is already outside the
interval (half-open); `YYYY-MM-DD` equals UTC midnight; `fact_timeline` gives
intervals and reasons without duplicates; the old-database migration fills the
columns. Baits: `at` exactly on the closing boundary; a forgotten fact is still
visible for a moment before it was forgotten while `fact_recall` stays silent.
