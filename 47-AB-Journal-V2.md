# 47 · AB Journal V2 — mandatory fields and every CLI command journaled

> Ready after **0.32.0** (idea `ab-v2-journal-complete`). Modules
> `src/ragraf/telemetry.py`, `src/ragraf/measure.py`, `src/ragraf/facade.py`,
> `src/ragraf/cli.py`; gate `tools/ab_audit.py`; check
> `tests/test_ab_journal_v2.py` (66 properties).

## Why

The MD.Viewer.Windows A/B run (23.12.2026) showed a journal that could not be
audited: `usage_call` had none of the A/B v2 fields (`query_id`, `phase`,
`accepted`, `hits`, `exit`); non-query CLI (`ensure`, `index`, `catalog`,
`usage`) wrote no journal rows at all; and the B report's `ragraf.calls=20`
did not match 12 `usage_call` rows. Phases had to be reconstructed by hand.

## Schema and field meanings

Catch-up migration in `Telemetry._ensure_schema`: `phase TEXT`,
`query_id TEXT` on both `usage_call` and `usage_session`; `accepted INTEGER`,
`hits INTEGER`, `exit INTEGER` on `usage_call`; index
`idx_usage_call_ab(phase, query_id)`. Old rows keep NULL — «not recorded».

| field | meaning |
|---|---|
| `phase` | experiment phase: `--phase` of a query op → facade, else `RAGRAF_PHASE` |
| `query_id` | question number: `--query-id` → facade, else `RAGRAF_QUERY_ID` |
| `accepted` | layer heuristic: 1 when the result is found and there is no error |
| `hits` | result length (`result_hits`: list length, or a known list key `hits`/`results`/`facts`/`items`/`families`/`pairs`/`intervals`); NULL — not applicable |
| `exit` | layer exit 0/1 for facade ops; the real command exit code for CLI rows |

`accepted` is the layer's heuristic, not the agent's verdict — the final
«fact accepted» decision lives outside the instrument.

## A/B mode defaults

- `RAGRAF_PHASE` / `RAGRAF_QUERY_ID` supply context for every command.
- When either is set and `RAGRAF_MEASURE` is not, the journal is enabled by
  default at `<cwd>/.work/measure.jsonl` (`.work` is excluded from the corpus,
  so the auto-journal does not move the corpus hash). An explicit
  `RAGRAF_MEASURE` still wins.
- Every CLI command except `query` (journaled per operation by the facade)
  writes a JSONL row with its real exit code: `op` = subcommand, `exit_code`,
  `found`/`accepted` = 1 on exit 0, `hits` = NULL. A journal write failure is
  named on stderr and never changes the command's exit code.

## Completeness and the ts boundary

- `measure.journal_completeness(rows)` — share of rows with `phase`,
  `query_id` and `exit_code` filled; an empty journal is `None`, not 1.0.
- `Telemetry.summary()` reports `journal_completeness` and
  `calls_with_ab_fields`; old NULL rows do not count as filled.
- `summary(since_ts=…, until_ts=…)` cuts a consistent snapshot by `ts`
  (epoch, inclusive), echoed in `filter.since_ts`/`filter.until_ts`.
  `ab_audit.py --until-ts <epoch|ISO>` cuts both the JSONL and
  `control.sqlite` by the same boundary.

## Gate `tools/ab_audit.py`

Input: a fixture directory with arms (`A/`, `B/`, …), each with
`measure.jsonl` (required), `summary.json` (`calls_total`, `chars_total`,
optional `tokens_total`) and `control.sqlite` (optional). Per arm:

1. 100 % of `measure.jsonl` rows have non-empty `phase` and `query_id`;
2. non-query CLI present: a row with `op` in `ensure`/`index`/`catalog`/`usage`;
3. `journal_completeness >= 0.95`;
4. `summary.json` recomputed from JSONL without mismatches;
5. `control.sqlite`: A/B v2 columns exist in `usage_call`/`usage_session`;
   100 % of `usage_call` rows (in the snapshot) have `phase` and `query_id`.

Exit code: 0 — all arms pass, 1 — findings listed, 2 — bad arguments/fixture
(missing directory, unparsable `--until-ts`). A one-arm fixture is a finding.

## Measured (23.12.2026)

`tests/test_ab_journal_v2.py` 66/66: migration keeps the old row with NULLs
and writes new records; environment context and explicit-field precedence;
completeness 1.0 / 1/3 / None; `measure.record` fields; A/B auto-enable;
end-to-end CLI `catalog` row (`op="catalog"`, `phase`, `query_id`,
`exit_code=0`, `accepted=1`); `summary` with `since_ts`/`until_ts`; `ab_audit`
clean fixture (exit 0), `--json`, `--until-ts` (ISO and bad → exit 2) and the
baits: row without `phase`, no non-query CLI, `summary.calls_total=20`,
`usage_call` row without `query_id`, old `control.sqlite` schema, empty
fixture, a late row beyond the snapshot boundary; `result_hits` variants.
`test_task_stats`, `test_telemetry_agent`, `test_telemetry_facts`,
`test_p2_features`, `test_measure`, `test_fact_export_erase` stay green.

Limits: `ab_audit.py` gates an A/B fixture, not the whole doctrine (it ships
through the `core` test group); `usage` CLI got no `--since-ts`/`--until-ts`
flags (the window lives in the summary API and the gate); rows recorded
before 0.33.0 have no A/B v2 fields — completeness is reported honestly.
