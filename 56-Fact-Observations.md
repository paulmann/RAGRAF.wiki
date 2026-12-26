# 56 · Fact Observations — append-only, superseded and the count N

> Idea `memory-append-only-superseded-n`, 7/10 (Pro, `memory-facts`). Module
> `src/ragraf/facts.py` (`observations`, `fact_observation`, `observe`);
> operation `fact_observe` (CLI `query fact_observe --fact-id …`, MCP
> `ragraf_fact_observe`); check `tests/test_fact_observations.py` (49
> properties); document `docs/03_implementation/FACT-OBSERVATIONS.md`.

## Why

A rule rewritten three times with a flip between right and wrong is cured by
append-only + superseded: never rewrite in place, every change is a new
revision, the dispute stays visible. A rule from a single run must carry **N**
and be stored as «one observation» — N=1 is a hypothesis, not a law; the
revision and N must survive history. RAGRAF's fact memory already had
append-only history (`fact_history`) and superseded links
(`fact_replace`/`fact_supersede`); the count N was missing.

## What was added

- `observations INTEGER NOT NULL DEFAULT 1` in `fact` and `fact_history`
  (tailing ALTER migration; old facts get N=1).
- Append-only observation log
  `fact_observation(obs_id, fact_id, version, observation, source_kind,
  source_ref, stated_at, author, note, observed_at)` — one row per observation
  with its provenance; only INSERT; the migration backfills one observation
  for old facts from their provenance.
- Operation **`fact_observe`** confirms the ACTIVE statement: value unchanged,
  version v → v+1, N → N+1; inside one transaction the previous version goes
  to `fact_history` with its own N (`action=observed`,
  `superseded_by="{id}:v{v+1}"`), the observation is written to
  `fact_observation`, the active row's provenance becomes the latest
  observation's. `expected_version` is a CAS precondition
  (`version_conflict`); TTL is not extended and an expired fact is not
  revived; a new value is `fact_replace`/`fact_supersede` and restarts N at 1
  (previous versions in history keep their N).
- Every fact carries `observations` (N), `strength` (`single_observation` at
  N=1, otherwise `multiple_observations`) and `observation_note` («одно
  наблюдение (N=1 — гипотеза, не закон)» / «подтверждено наблюдениями: N») in
  store, observe, replace, recall, asof and timeline; `fact_history` returns N
  for every version plus `observation_rows`; `fact_export` adds
  `observation_log` and `total_observations`; `fact_erase` deletes the log
  rows too.
- Provenance of an observation is checked by source kind (stated/document
  need a ref, system only in a system namespace, empty kind → legacy with a
  warning); confidence rules stay with the statement; the log never stores
  the value — only the provenance of who observed it.

## Surface and contract

New operation and tool: 120 operations, 127 MCP tools, 28 subcommands, 34
capabilities; fingerprint `67323cb169ae`; contracts `fact_observe` and
`ragraf_fact_observe` pinned by the owner. `memory-facts` (Pro) is unchanged:
on Community the operation answers `EditionRefusal` naming the capability.

`tests/test_fact_observations.py` 49/49; pre-existing fact suites stay green
(`test_facts` 37/0, `test_fact_supersession` 40/0, `test_fact_provenance` 21/0,
`test_fact_temporal` 31/0, `test_fact_export_erase` 37/0, `test_fact_ttl_classes`
19/0, `test_fact_cas` 23/0, `test_fact_recall_ranking` 41/0).
