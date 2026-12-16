# 30 · Validator Regressions — the price of the faithfulness gate

> Ready after **0.25.0** (idea `answer-validator-regressions`). Operation
> `answer_validator_regressions`, tool `ragraf_answer_validator_regressions`,
> capability `answer-generation` (enterprise, 8/10). Module
> `src/ragraf/generate.py`.

## Why

Citation validation is not free. Rejecting an address outside the passages
(`invented_citation`) or an answer without citations (`no_citations`) also
rejects correct answers: in the study post-validation gave 0 corrections and
7 regressions over 354 answers — citation precision rose 87.2 → 99.6 %, coverage
fell 100 → 94.9 %, false abstentions rose 0.7 → 4.3 %. "Became more cautious" is
not an improvement unless the price is in the report.

## Same generations, validation off and on

`answer_validator_regressions` takes saved RAW generations — model text plus
the context passages (`src/ragraf/generate.py:507`, `load_generations`) — and
judges each one twice against the same rubric (`bench/answer_rubric.yaml`):

| Mode | What the user would get |
|---|---|
| off (`deliver_off`) | the raw text as is; citations are split into confirmed and invented by the passages |
| on (`deliver_on`) | `validate`: a correct answer passes; a rejected one becomes a refusal with its code, and the invented addresses are kept as evidence |

The comparison (`src/ragraf/generate.py:661`, `validator_compare`) reports,
separately: **corrections** (raw failure → passed with the validator),
**regressions** (raw pass → validator rejected), **false refusals** of the
validator, rejections by code (`rejected_no_citations`,
`rejected_invented_citations`, `rejected_other`), and **citation precision and
coverage before and after**. A scenario without a generation is a `no_answer`
failure in both modes; an extra generation is named in `unused_generations`.

## Acceptance rule

If the validator rejects a correct answer, the answer shows up in
`regressed_ids` and `false_refusals_on`; it is not hidden behind "became more
cautious". A rejected answer is a refusal for the rubric, so a scenario that
expects a refusal counts it as a correct refusal and a scenario that expects an
answer counts it as a regression — both visible at once.

## Boundaries

* No model, no regeneration: the comparison runs on saved generations only.
* The validator itself is not changed; word-form normalisation belongs to
  `bench-judge-validation`.
* Precision "after" is computed over delivered (accepted) answers; rejected
  answers carry their invented addresses in `rejected_invented`.

## Checks

`tests/test_generate.py` — 78 properties, 25 in the validator section: raw
delivery keeps a confirmed citation; invented citation is visible when off but
rejected when on; no-citation answer rejected; honest refusal accepted;
correction and regression counted on the same generations; a correct answer
without citations is a regression (the bait); citation precision 0.5 → 1.0 and
coverage 1/3 → 1 in the example; code counters; missing generation is
`no_answer`; schema refuses duplicate id, extra key, `start_line < 1` and a
passage without `path`.
