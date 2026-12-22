# 43 · Flaky vs Regression — block on a flip, then classify

> Ready after **0.31.0** (idea `flaky-vs-regression-classification`). Module
> `src/ragraf/quality_cases.py`, operation `quality_pair`; check
> `tests/test_flaky_classification.py` (27 properties).

## Why

A previously passing case flips once: without a rule the team either treats
the gate as noise ("known flaky, ignore") or blocks forever. The rule is the
opposite order: block first, rerun 3–5 times, then separate a deterministic
regression from a flake — and quarantine only after classification, as debt.

## What changed

`quality_pair` / `ragraf_quality_pair` accept optional `reruns`:

```json
{"A": ["fail", "ok", "ok"]}
{"A": {"statuses": ["fail", "ok", "ok"], "owner": "agent:core"}}
```

`classify_flip(statuses, owner)` (pure function):

| Reruns | Classification | Block | Action |
|---|---|---|---|
| fewer than 3 | `needs_reruns` | yes | `block_then_rerun` |
| all `fail` | `regression` | yes | `fix` (quarantine not allowed) |
| 0–1 `fail` of ≥3, rest `ok` | `flaky` | no | `assign_owner` / `track_with_owner`, `debt=true`, `quarantine_allowed=true` |
| 2+ `fail`, not all | `mixed` | yes | `block_more_reruns` |
| `unknown` among statuses | `mixed` | yes | `block_more_reruns` |

The answer carries per-case `classification`, top-level `classifications`,
`blocked`, `quarantine_allowed`; if every flipped case is `flaky` the verdict
is `flaky` (neither `worse` nor `better`). Without `reruns` behaviour is
unchanged: `worse`, `blocked=true`, classification `needs_reruns`. `same_state`
still yields `not_sure`; reruns never make it worse. Quarantine is allowed only
after a `flaky` classification and is marked as debt, not as a fix.

## Measured (22.12.2026)

`tests/test_flaky_classification.py` 27/27 (all `classify_flip` outcomes,
traps: 2 of 3 → mixed, `unknown` among reruns → mixed, reruns for a non-
regressed case ignored, old `worse` without reruns). `tests/test_quality_cases.py`
49/49. Contract pins `quality_pair` and `ragraf_quality_pair` approved by the
owner; surface counts unchanged (114/121/33). §4a baseline: C# 10/10, A/B
holds, RAGRAF auto 7/10, code 8/10.
