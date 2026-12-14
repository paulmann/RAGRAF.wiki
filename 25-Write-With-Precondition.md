# 25 · Write With a Precondition — check and write are one step

> Added in **0.24.0**. Operations `fact_replace` and `fact_forget`, capability
> `memory-facts` (pro). Module `src/ragraf/facts.py`.

## Why

A fact store that checks first and writes second leaves a gap. An agent reads
version 1, decides to replace the value; another agent replaces the same fact in
between. The first write still succeeded — it just overwrote work it never saw,
and the history says nothing about the collision. "Re-check right before the
write" only makes the gap smaller; it does not close it.

## What changed

The write now carries the version it was based on (`expected_version`) and is
applied by a single conditional statement
(`UPDATE ... WHERE fact_id = ? AND version = ?`, `src/ragraf/facts.py:434`).
If the version moved, the transaction rolls back as a whole — value and history
row both — and the answer is a machine-readable refusal.

| Situation | Answer |
|---|---|
| `expected_version` matches | applied, version 1 → 2 |
| the fact changed after the read | `version_conflict`, `retryable: true`, `detail` names `expected_version` and `current_version` |
| no such fact | `fact_not_found`, `retryable: false` |
| the fact was forgotten | `fact_gone`, `retryable: false` |
| `expected_version` omitted (0) | old behaviour: no precondition |

The same precondition guards forgetting (`src/ragraf/facts.py:512`), so a fact
that was replaced after the read is not silently tombstoned.

## The key race is closed by the index, not by a check

`fact_store` still looks for an active record with the same key — but only to
say *which* record is in the way. The decision belongs to the partial unique
index `idx_fact_identity`: two processes that both passed the check collide
there, and the loser gets the same `fact_exists` refusal (with `race: true`)
instead of a raw `sqlite3.IntegrityError` (`src/ragraf/facts.py:318`). A
constraint is enforced; a check is agreed upon.

## One retry, then escalate

Only `version_conflict` is worth retrying, and it names the current version, so
one re-read is enough; a second conflict means another writer keeps touching the
same key. `fact_gone` and `fact_not_found` are terminal. The answer says which
one it is in `retryable`, not in prose.

## Boundaries

* No process-level locking: the precondition lives in SQL, not in a mutex.
* Declaring a dependency on write (the third part of the idea) is **not** here:
  the fact layer has no dependency model.
* `expected_version` is optional, so existing callers keep their behaviour —
  37 properties of `tests/test_facts.py` and 21 of `tests/test_fact_provenance.py`
  stay green.

## Checks

`tests/test_fact_cas.py` — 23 properties: applied replacement, refusal on a stale
version with the value untouched and no extra history row, refusal naming both
versions, terminal refusals, omission of the precondition, two connections racing
on a file database, and the key race returning `fact_exists` instead of an
sqlite exception. Baits: the preliminary key check is disabled, so the refusal
must come from the index; a stale version against a forgotten fact must be
`fact_gone`, not a version conflict.
