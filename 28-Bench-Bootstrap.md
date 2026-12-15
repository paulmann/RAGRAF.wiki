# 28 · Bench Bootstrap — confidence intervals, set hash and a frozen holdout

> Ready after **0.24.0** (idea `bench-bootstrap-ci`). Module `src/ragraf/bench.py`,
> operation `bench_run` / tool `ragraf_bench_run` (capability `bench-harness`,
> enterprise); check `tests/test_bench_harness.py` (50 properties).

## Why

A point estimate cannot say whether a difference is signal or noise: with 16
questions one verdict moves the metric by 6.25 p.p. The bench also could not
tell whether a change in the metric came from better search or from an edited
question set.

## What changed

`bench_run` always reports the provenance of the measurement:

| Field | Meaning |
|---|---|
| `set.sha256` | SHA-256 of the canonical normalised set (formatting/comments do not change it, a question edit does) |
| `set.holdout_sha256` | SHA-256 of the frozen `holdout` part only |
| `set.splits` | counts of `dev` / `holdout` questions |
| `config` | `rev`, `k`, `limit`, `split`, `seed` |
| `rows` | raw per-question rows, each with its `split` |

A question may carry `split: dev` (default) or `split: holdout`. `bench_run`
runs **only `dev`** unless `split=holdout` or `split=all` is asked explicitly:
the holdout is not used for tuning.

With `baseline` (a JSON of a previous run), the answer adds `bootstrap`:

- paired percentile bootstrap of the **current − baseline** verdict score
  (`hit=1`, `partial=0.5`, `miss=0`), in percentage points;
- 95 % CI, `significant`, `n_pairs`, per-question `pairs`;
- the unit is a **question**: repeats are averaged first, so 120 scenarios × 3
  repeats give n=120, not 360; `unknown` is excluded;
- the seed is fixed (`BOOTSTRAP_SEED=20261215`; `seed` overrides), so the same
  input yields the same interval;
- `same_set` compares the set SHA-256, `rev` names both revisions. Different
  sets give `same_set=false` and a line in `limits` — the difference mixes a set
  change with a search change;
- fewer than two pairs gives `ci95=None` with a reason, never a made-up zero.

```
python tools/ragraf.py --json -p config/ragraf.yaml query bench_run > .work/base.json
python tools/ragraf.py --json -p config/ragraf.yaml query bench_run --baseline .work/base.json
python tools/ragraf.py -p config/ragraf.yaml query bench_run --split holdout --seed 7
```

## Measured (15.12.2026, rev-1962)

`bench/eval.yaml`: `set.sha256` `50e63e7e4704…`, `splits {dev: 16, holdout: 0}`;
baseline against itself: `delta_pp 0.0`, `ci95 [0.0, 0.0]`, `n_pairs 16`,
`same_set true`. Synthetic tests: 120×3 repeats → `n_pairs=120`,
`observations 360/360`; a +50 p.p. shift is significant, ±50 p.p. on 6
questions is not.

## Limits

- The metric is the verdict score; a purely binary “hit rate” is the same score
  when every verdict is hit/miss.
- The percentile interval with very few questions is wide by construction —
  that is the point, not a defect.
- `bench/eval.yaml` stays frozen: `truth=drift` rows are reported, not silently
  followed.
