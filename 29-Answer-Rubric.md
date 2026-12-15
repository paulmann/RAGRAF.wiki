# 29 · Answer Rubric — judge the answer, not only the retrieval

> Ready for the release after **0.24.0** (idea `answer-quality-bench`).
> Operation `answer_rubric`, tool `ragraf_answer_rubric`, capability
> `answer-generation` (enterprise, 9/10). Module `src/ragraf/generate.py`,
> rubric set `bench/answer_rubric.yaml`.

## Why

A retrieval verdict and the quality of the answer disagree. With Recall@5 at
1.000 an answer can still miss a required fact or cite the wrong file. Mixing
"the hit contains the target" with "the answer is right" hides which of the
two failed: search, generation, or citation validation. The rubric is a
separate layer over saved generations, so the same answers can be compared
across models, prompts and post-validation.

## What a scenario expects

| Field | Meaning |
|---|---|
| `expect_behavior` | `answer`, `refuse` (the context has no answer) or `clarify` |
| `required_facts` | statements the answer text must cover (token share ≥ 0.8) |
| `allowed_sources` | path prefixes a confirmed citation must start with |
| `min_citations` | how many confirmed citations are required |

The judge has no model (`src/ragraf/generate.py:376`): it reads the behaviour
from the answer record (`absent` → refusal, a clarification phrase → clarify),
checks fact coverage by tokens, citation precision (`citations` against
`invented`), allowed sources and the citation minimum. Each failed criterion is
named in `reasons`, so a failure is diagnosable.

## Reading the summary

`answer_rubric` evaluates a file of saved answers (`answers` — reproducible,
no model needed) or runs `answer` for each scenario (`live=true`; without a
model the scenario lands in `unavailable`, not in a failure)
(`src/ragraf/facade.py:12483`). The summary reports: the share that passed the
rubric (`pass_share`), fact coverage, citation precision and coverage, and
correct / false / missed refusals (`src/ragraf/generate.py:434`). A scenario
with no answer is a `no_answer` failure, not a pass.

## Boundaries

* Word forms are not normalised: `сканером` does not cover `сканер`. The strict
  measure is what the reader sees; normalisation is a separate idea
  (`bench-judge-validation`).
* The rubric judges the text and its links, not the truth of the reasoning.
* Comparing runs is fair only on the same set (fixed in `bench/answer_rubric.yaml`)
  and the same index revision — the envelope carries the revision.

## Checks

`tests/test_generate.py` — 53 properties, 31 in the rubric section: behaviour
answer / refuse / clarify / unresolved; fact coverage by tokens; missing fact is
a failure; invented citation lowers precision (2/3 in the bait); words right but
source outside the allowed list fails; citation minimum; honest refusal passes;
summary counts passed share, false and missed refusals, and keeps `unavailable`
out of the denominator; a missing answer is `no_answer`; the schema refuses an
extra key and a duplicate id; the shipped `bench/answer_rubric.yaml` loads clean
and contains a refusal scenario.
