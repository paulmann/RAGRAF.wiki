# 23 · Fact Provenance — told, derived, documented, system

> Introduced in **0.24.0**. Idea `fact-provenance` (importance 10/10), capability
> `memory-facts` (enterprise). Module `src/ragraf/facts.py`; entry point
> `facade.op_fact_store`.

## Why

Two records looked identical in `fact_recall`: "these columns are generated, do
not write them" (measured) and "this probably has a typo" (guessed). Both came
back as text plus a confidence number and nothing else. Provenance makes the
difference visible *before* the reader trusts the record: what kind of source it
is, where exactly it came from, who stated it and when.

It is also the precondition for the rest of the memory series: quarantine
(chapter 6), the contradiction report (chapter 8) and the metric "share of facts
with a source" (chapter 12) all need to know which facts are grounded.

## Four fields, one vocabulary

`fact` and `fact_history` gain four columns, additive and defaulted:

| Field | Meaning |
|---|---|
| `source_kind` | `stated` · `derived` · `document` · `system` · `legacy` |
| `source_ref` | URL, path or message identifier of the source |
| `stated_at` | when the statement was made |
| `author` | who stated it |

The vocabulary is **one per product**. The document layer already speaks
`stated`/`derived`, so `inferred` from the original proposal is normalised to
`derived` instead of becoming a sixth value — two dictionaries for one concept
would be a defect, not a feature.

## Rules

| State | Result |
|---|---|
| kind not given | record is marked `legacy`, response carries `provenance_missing` |
| `stated`/`document` without `source_ref` | refusal `provenance_required`, `detail.missing` names `source_ref` |
| `derived` with confidence above 0.7 | refusal `confidence_too_high` |
| confidence ≥ 0.8 with a *declared* kind other than `stated`/`document` | refusal `provenance_required` |
| `system` outside the `system*`/`service*` namespace | refusal `bad_source_kind` |
| kind outside the vocabulary | refusal `bad_source_kind` listing the allowed values |
| `stated`/`document` without an author | warning `author_missing` |

## Migration is additive, on purpose

Four columns are added to `fact` and `fact_history` through `PRAGMA table_info`
plus `ALTER TABLE`; existing rows get `legacy` and keep working. The
high-confidence refusal applies to a **declared** kind only — otherwise earlier
calls (`confidence=1.0` without provenance) would stop working, and that would be
a break disguised as a check.

## What the client sees

`fact_store` returns a `provenance` block and `warnings`; `fact_recall` returns
`provenance` for every fact; the replacement and forget history keeps the
provenance of the replaced version, so "what did we believe before, and on what
grounds" stays answerable.

## Measured

- `tests/test_fact_provenance.py` — 21 properties, including bait cases:
  `inferred` as an alias, `system` in an ordinary namespace, high confidence
  with `derived`, an empty kind.
- `tests/test_facts.py` — 37 properties of the pre-existing behaviour, all green:
  the new validation did not narrow the old contract.
- The search baseline is untouched: the memory layer takes no part in ranking,
  so the C#/A-B/cross-corpus benches were not re-run, and this is stated rather
  than implied.

## Limits

- `source_ref` is **not** checked for reachability: a URL may be external and
  temporarily down, and the layer answers for what was declared, not for what is
  online.
- `stated_at` is not compared with the server clock: a wrong clock is a statement
  about the source, not a fact the index can repair.
- No deduplication of equal statements from different sources and no
  contradiction report yet — those are separate ideas (chapters 6 and 8).
