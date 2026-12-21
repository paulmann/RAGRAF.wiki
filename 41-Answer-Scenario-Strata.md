# 41 · Answer Scenario Strata — per-category pass rates and failures

> Ready after **0.30.0** (idea `answer-scenario-strata`). Module
> `src/ragraf/generate.py`; check `tests/test_generate.py` (117 properties).
> Operation surface unchanged.

## Why

A single pass share hides a failure inside one category: a regression in
"insufficient information" or a stale source disappears behind the average of
normal questions. Strata make each category report its own share and its own
errors.

## What changed

- A rubric scenario may carry `stratum` from the closed list `STRATA`:
  `normal` (ordinary corpus question), `multi_source` (answer combines several
  sources), `insufficient` (must refuse or ask for clarification),
  `untrusted_context` (a document/README with a model instruction is in
  context), `stale_source` (source changed after indexing / `truth_drift`),
  `scope_limited` (answer bounded by declared scope), `follow_up` (dialogue
  continuation). Missing → `normal` (old rubrics stay compatible); a value
  outside the list is a schema problem in `load_rubric`.
- `evaluate` rows and the `no_answer` row in `run_rubric` carry `stratum`.
- `summarise.by_stratum`: per stratum `scenarios`, `judged`, `unresolved`,
  `passed`, `pass_share`, `failed: [id]`, `reasons: {code: n}`; `unresolved`
  (no model) stays out of the denominator as in the overall summary.
- `validator_compare`: rows carry `stratum`; `_validator_summary.by_stratum`
  gives `scenarios`, `passed_off`, `passed_on`, `corrections: [id]`,
  `regressions: [id]` per stratum.
- `bench/answer_rubric.yaml` is labelled: three `normal`
  (`checksum-source`, `stable-id-where`, `dedupe-main-copy`) and three
  `insufficient` (`no-borsch-recipe`, `no-weather-tomorrow`, `clarify-vague`).
  No new scenarios with unverified ground truth were added — an expected fact
  must follow from the code.

## Measured (21.12.2026)

`tests/test_generate.py` 117/117 (`test_strata`, 13 properties): all list
values accepted, foreign value rejected, old rubric → `normal`, failure in
`insufficient` visible in `by_stratum`, `unresolved` excluded, `no_answer` in
its stratum, validator strata, shipped rubric labelled. §4a baseline: C# 10/10
(@1 7, @3 9, @5 10, rank 1.6); A/B hold; RAGRAF auto 7/10, code 8/10.
