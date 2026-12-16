# 29 · Bench Judge Validation — word forms, two measures and κ

> Ready after **0.24.0** (idea `bench-judge-validation`). Module
> `src/ragraf/bench.py`; check `tests/test_bench_harness.py` (81 properties).
> Capability `bench-harness` (enterprise), operation surface unchanged.

## Why

`token_recall` compared casefolded tokens with no morphology: «32 часа» and
«32 часов» did not match, and a correct answer was scored as a miss — exactly
the failure the article's rubric hit. Simple agreement of 93 % can hide
κ ≈ 0.3, so agreement alone does not prove a rubric.

## What changed

- **Two separate measures.** The strict `token_recall` is unchanged
  (`answer_recall`, `evidence_recall` keep the old numbers). The new
  `token_recall_normalized` compares light Russian stems (`stem_ru`: up to two
  endings stripped, at least 3 characters, Cyrillic only). `judge_passage`
  reports `answer_recall_norm` and `evidence_recall_norm` next to the strict
  pair; the verdict uses verbatim or normalized threshold; the row and
  `summary.judges.passage` name the judge version `passage-v2-forms`.
- **Cohen's κ.** `cohen_kappa(first, second)` returns observed agreement,
  expected agreement, κ and the matrix; a degenerate matrix (pe=1) gives
  `kappa=None` with a reason, never a zero.
- **Independent verdict check.** `verdict_agreement(rows_a, rows_b, sample=0,
  seed=0)` matches rows by question id, reports agreement/κ, a deterministic
  `random.Random(seed)` sample, disagreements by id and extra ids
  (`only_a`/`only_b`) excluded from agreement.
- **Rescoring saved rows.** `rescore_saved(saved)` recomputes passage rows of a
  saved `bench_run` (needs `context` from `include_context=True` and
  `expected.answer`/`evidence`). It reports `judge_before`/`judge_now`,
  `hits_before`/`hits_after`, `became_hit`/`became_miss` and per-row `shifts`
  with both measures. Rows without context are named in `missing_context` with
  the reason, not silently dropped.

## Measured (16.12.2026, rev-1964)

Live `bench_run` on `bench/eval.yaml`: `summary.judges.passage ==
"passage-v2-forms"`, passage rows n=0 (the set has none), totals unchanged 7
hit / 9 miss / 0 unknown. Tests: «32 часа» vs «32 часов» — strict 0.0,
normalized 1.0, verdict hit; κ 0.5 on the known table, 1.0 on identical,
`None` on pe=1; `rescore_saved` turns one saved miss into hit and names the
shift; missing context gives a reason.

Defect found on the way: `judge_passage` raised `IndexError` for a hit without
`path` (`_addresses(hits)[0] if hits`); fixed by checking non-empty
`_addresses(hits)`.
