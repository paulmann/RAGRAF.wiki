# 42 · Fact Quality Bench — a golden set and metrics for the facts memory

> Idea `fact-quality-bench` (21.12.2026, enterprise extension of
> `bench-harness`; no new capability/operation: 114 operations, 121 tools,
> 33 capabilities, fingerprint `1bfaad2e8393`). Document
> `docs/03_implementation/FACT-QUALITY-BENCH.md`. Set
> `bench/facts_eval.yaml`; module `src/ragraf/factbench.py`; CLI
> `tools/bench_facts.py`; check `tests/test_fact_quality_bench.py` (32
> properties, in the `core` suite).

## Why

The index had a labelled set and judges; the facts memory had none — "the
memory got better" was a claim without a number. The set gives 40 questions of
four families and measures recall, as-of accuracy, source share, contradictions
caught before the answer and token cost.

## The set (`bench/facts_eval.yaml`, schema 1)

- `seed` — fixture of 32 actions: 18 facts about the corpus with dates,
  sources and tags; 6 deliberate conflicts (`store` on an occupied key with
  `expect_refusal: true` → `fact_exists`, the contradiction found BEFORE the
  answer); 7 replacements and 1 forget; one TTL-expired fact (`tone`); two
  `derived` facts without a source (so the source share is measured, not 100 %
  by construction).
- `questions` — four families of 10:
  - `fact_recall` — what is known about X; `recall(order_by="relevance")` top-3;
  - `fact_asof` — what was true on a date (half-open interval `[valid_from, valid_to)`);
  - `fact_changes` — what changed over a period (`timeline` intervals opening/closing);
  - `fact_related` — what is linked to tag Y (active facts with the tag).

The schema is closed: an extra key, an unknown kind, a duplicate `id`, a key
outside the fixture, an unparsable date — problems, the set is refused.

## Metrics (`summary`)

| Metric | Meaning |
|---|---|
| `recall_at_k` | share of `fact_recall` questions with all expected facts in top-k (k=3) |
| `asof_accuracy` | share of `fact_asof` questions whose slice values match |
| `changes_accuracy` | share of `fact_changes` questions with the exact changed-subject set |
| `related_accuracy` | share of `fact_related` questions with the exact tag set |
| `source_share` | share of facts shown in answers that name a `source_ref` |
| `contradictions_detected` / `expected` | `fact_exists` refusals vs conflicting attempts |
| `tokens_est` | answer cost estimate: chars of returned facts / 4 |

Per-question rows carry `verdict` (`hit`/`partial`/`miss`/`unknown`), `found`,
`expected`, `metrics`; `digest` is the SHA-256 of canonical rows+summary —
two runs on the set give the same digest byte-for-byte.

## Run and compare

```powershell
python tools/bench_facts.py -p config/ragraf.yaml --label base --out .work/bench-facts-base.json
python tools/bench_facts.py -p config/ragraf.yaml --label new --out .work/bench-facts-new.json `
    --baseline .work/bench-facts-base.json
```

Comparison uses `bench.compare_runs` (paired percentile bootstrap per
question, hit=1/partial=0.5/miss=0) with `same_set` by `set.sha256` — which now
covers the fixture too (`seed_sha256` separately): editing the fixture is a
change of the facts-memory input and must be named. Nothing live is read or
written: `FactStore` on `:memory:`; only the active revision number comes from
the corpus for provenance.

## Measurement (21.12.2026)

```
40 questions: hit 40, partial 0, miss 0, unknown 0
recall@3 100.0 · as-of 100.0 · changes 100.0 · tags 100.0 ·
source share 88.2 % (15/17) · contradictions 6/6 · ~986 tokens
digest 50cc889a17cf; identical runs: delta_pp 0.0, same_set true
```

## Boundaries

- No `bench_run` wrapper for fact sets (operation and contract unchanged); the
  runner is `tools/bench_facts.py`.
- "Related" is by tag — there is no fact-edge graph yet (`fact-edge-graph`).
- The set is a fixture about the project; a live `control.sqlite` run and a
  release-gate threshold are the next steps.
- The module, the CLI and the test are excluded from the Community build
  (`manifest.toml`, `manifest-enterprise.toml`, `inventory.toml`).
