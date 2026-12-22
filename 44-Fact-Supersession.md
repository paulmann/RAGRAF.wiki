# 44 · Fact Supersession — a reason for every change, and a contradictions report

> Idea `fact-supersession` (22.12.2026, Pro capability `memory-facts`).
> Document `docs/03_implementation/HARNESS-MEMORY.md`; check
> `tests/test_fact_supersession.py` (40 properties). Surface: 116 operations,
> 123 tools, 28 subcommands, 33 capabilities, fingerprint `3dcd6f920a6f`.

## Why

A replacement used to explain nothing: `reason` came back in the answer and was
not stored on the old version's history row; there was no `superseded_by`; a
contradiction between two statements about one subject was visible to a human,
not to the system.

## What changed

- **`fact_supersede(fact_id, value, reason, valid_to="")`** — replacement with a
  mandatory reason (empty → `reason_required`) and an optional end of validity
  for the new value (`valid_to`: `YYYY-MM-DD` or epoch; the interval stays
  half-open `[valid_from, valid_to)`; a bad date or `valid_to <= now` →
  `bad_date`).
- **History keeps the link**: additive migration adds
  `fact_history.superseded_by = "{fact_id}:v{version}"` and `fact.reason`
  (the write/replace reason of the active row; `replace` without a reason keeps
  the previous one). `fact_history`, `replace` and `supersede` answers carry
  `superseded_by`.
- **`reason_required` on a contradiction**: `fact_store` with confidence
  >= 0.8 on the same subject and a close predicate with a different value,
  while an active fact already holds another value, is refused without
  `reason` (detail names `conflict_fact_id`, `conflict_predicate`,
  `conflict_value`); with a reason the fact is written. Close predicates
  (`_predicates_close`): normalized forms (`casefold`, ё→е, punctuation →
  space) are equal or one is a word-boundary prefix of the other — «цена» and
  «цена за штуку» are close, «цвет» and «размер» are not. An occupied exact key
  is still `fact_exists`.
- **`fact_contradictions(namespace, subject, min_confidence=0.8, limit=200)`** —
  pairs of active (`is_deleted = 0`) facts of one namespace+subject with close
  predicates, different values and confidence >= threshold; both sides carry
  provenance (`fact_id`, `predicate`, `value`, `confidence`, `source_kind`,
  `source_ref`); deterministic order; `min_confidence` outside 0..1 →
  `bad_confidence`. A TTL-expired fact is still visible here: expiry hides a
  fact from recall, it does not make knowledge consistent.
- **`fact_replace` keeps its contract** (reason optional) and also fills
  `superseded_by` and accepts `valid_to`.
- CLI `fact_supersede` / `fact_contradictions` (`--valid-to`, `--reason`);
  MCP `ragraf_fact_supersede` / `ragraf_fact_contradictions`; both operations
  belong to `memory-facts` (pro).

## Checks

`tests/test_fact_supersession.py` — 40 properties: supersede without reason is
refused and nothing changes; with a reason version +1, history holds `reason`
and `superseded_by`; `valid_to` closes the new interval (half-open `asof`
before/after the date), bad dates → `bad_date`; `replace` still works without
a reason and fills `superseded_by`; store contradiction guard with baits (equal
value, confidence < 0.8, far predicate, other namespace — no reason needed;
occupied key → `fact_exists`); contradictions report with baits (low
confidence, equal values, far predicates, forgotten facts excluded), filters,
deterministic order, `bad_confidence`; catch-up migration on an old schema;
CLI/MCP declarations.
