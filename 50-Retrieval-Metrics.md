# 50 · Retrieval Metrics — context quality on provenance, no LLM judge

> Ready after **0.33.0** (idea `retrieval-metrics`). Code
> `src/ragraf/quality_loop.py` (Retrieval-метрики section), `ops` passed from
> `Facade.op_quality_suite`; datasets `bench/eval.yaml` (code) and
> `bench/eval_docs.yaml` (documents); check `tests/test_retrieval_metrics.py`
> (45 properties).

## Why

`quality_loop.suite` measured index properties and behaviour cases; `bench_run`
judged gold questions, but there was no RAGAs-style score of the retrieved
context itself — how relevant the top-k hits are to the question, how
complete they are on expected evidence, and whether the cited addresses are
grounded in the corpus — across both layers (documents and code), closed into
the quality journal.

## Three deterministic metrics (rules on provenance, no LLM judge)

| metric | question | how it is computed |
|---|---|---|
| **Context Relevance** | is the returned context relevant to the question | share of top-k hits whose `path` is in the gold: definition → `expect.path`; callpath → caller paths ∪ `expect.path`; feature → `expect.paths`; docs → `expect.paths`. Empty hits → `None` («no context»), not 0 |
| **Evidence Recall** | is the gold evidence found | definition — the symbol is found by `op_symbol` in the gold file or a hit covers the expected line; callpath — share of expected callers in proven `op_callers.items`; feature — share of target paths in hits; docs — share of `expect.evidence` phrases found in hit text by `token_recall_normalized ≥ 0.8` |
| **Faithfulness** | are cited addresses grounded in the corpus | share of addressed hits (path + start_line / locator) resolving to the corpus: file exists, line within the file and non-empty (`bench.Truth`); for definition the cited line must contain the symbol. Unaddressed hits are not counted; no addresses → `None` |

Layers: **code** — `bench/eval.yaml` (16 definition/callpath/feature
questions); **documents** — `bench/eval_docs.yaml` (6 questions: `expect.paths`
+ verbatim `expect.evidence`, checked against files on 2026-12-25). A failed
question or layer is named in `reason` and does not cancel the rest.

## Closed into quality-loop

- `quality_loop.suite(..., ops=None)` returns a `retrieval` block
  `{ok, reason, k, layers: {code, docs}, limits}`; `op_quality_suite` passes
  the facade as `ops` to `quality_loop.run`. Without `ops` the block is
  `ok=false` with a reason (state with a reason, not an exception).
- **`retrieval` is excluded from `digest`** (like `cases`, C7): question sets
  and search calls are not index state — two runs on an unchanged index with
  and without `ops` yield the same digest.
- `quality_diff` compares `retrieval` in a separate `retrieval_changed` block
  (layer/metric pairs, `from`/`to`, `totals.retrieval_changed`): a change on
  the same revision gives verdict «расхождения»; a run without the block
  behaves as before.

## Measured (25.12.2026)

`tests/test_retrieval_metrics.py` 45/45: definition hit CR/ER/F=1, miss 0,
hit without address → F=None, address outside the file → F=0, line without
the symbol → F=0, empty hits → CR=None/ER=0; callpath ER=0.5 for 1 of 2
callers; feature CR/ER=2/3; docs CR=1, ER=0.5 (one of two phrases), F by
locator; `_retrieval_block` without ops and with a broken dataset; `diff`
catches a retrieval change on the same revision, equal metrics → «без
изменений», a run without the block → previous verdict; `bench/eval_docs.yaml`
agrees with the files; live integration: `suite(ops=facade)` returns both
layers and the digest matches the run without `ops`.

Live run on rev-2121 (25.12.2026): code — context_relevance 0.145,
evidence_recall 0.781, faithfulness 0.575 (16 questions); documents —
context_relevance 0.4, evidence_recall 1.0, faithfulness 1.0 (6 questions). Low code CR is honest:
top-5 hits are often documents and other files; some `eval.yaml` definition
lines have drifted from the code, so definition ER matches the symbol by the
gold file rather than the old line.

Limits: the judge is rules (relevance = gold address or phrase, not semantic
similarity); `bench/eval.yaml` is frozen at 2026-12-06 (line drift is tracked
by `Truth`); document Evidence Recall compares phrases against the `snippet`
window (1200 chars), not the whole document; `retrieval` does not affect the
index digest verdict, only `retrieval_changed`.
