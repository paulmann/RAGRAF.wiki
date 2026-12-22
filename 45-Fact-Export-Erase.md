# 45 · Fact Export and Erase — every version out, and a real right to be forgotten

> Idea `fact-export-erase` (23.12.2026, Pro capability `memory-facts`).
> Document `docs/03_implementation/HARNESS-MEMORY.md`; check
> `tests/test_fact_export_erase.py` (37 properties). Surface: 118 operations,
> 125 tools, 28 subcommands, 33 capabilities, fingerprint `3f8c76f04d9d`.

## Why

`fact_forget` is a soft delete: it writes a tombstone and history, and the row
stays. That is right for an audit, but not enough for the right to erasure —
the row and the history remain, and derived indexes (FTS) were not touched.
There was no export either.

## What changed

- **`fact_export(namespace, subject, fact_id)`** — a read-only operation: a
  JSON-compatible slice `facts` (the `fact` rows, including forgotten ones with
  `is_deleted=1`) and `history` (all `fact_history` rows) with provenance,
  validity intervals, `reason` and `superseded_by`; deterministic order
  (`fact_id`, `history_id`); an empty slice is an answer, not an error.
- **`fact_erase(fact_id, subject, namespace, reason, confirm)`** — physical
  deletion of the `fact` and `fact_history` rows of the selected facts and of
  their derived `fact_fts` entries. Three guards:
  - a reason (`reason_required`) and a scope (an empty call is
    `scope_required` — a stray call never wipes the corpus);
  - without `confirm=True` the call is refused with `confirmation_required`
    and a preview (`facts`, `history`, `fact_ids` up to 20) — nothing changes;
  - before deletion a backup is written to
    `<ragraf_dir>/backups/facts-erase-<YYYYMMDD-HHMMSS>.json` (failure aborts:
    `backup_failed`, nothing deleted); after it an audit note is added
    (`NotesStore.add`, `task=fact_erase`): «стёрто N фактов, M строк истории;
    основание; кто» — an audit failure does not cancel the deletion and is
    named `audit_error`.
  The answer carries `residual_fts` (0 — no leftovers), `fts_removed` and
  `elapsed_ms`.
- **Rights**: `ragraf_fact_erase` is an `ADMIN_TOOLS` entry (`access.py`) — a
  read token cannot call it; `ragraf_fact_export` stays a read. `forget` stays
  soft and its behaviour is unchanged.
- CLI `fact_export` / `fact_erase` (`--confirm`), MCP
  `ragraf_fact_export` / `ragraf_fact_erase`; both operations belong to
  `memory-facts` (pro).
- **Boundary named**: the backup file holds the erased rows (a restore point
  for the operator) — it lives under `.ragraf/backups/`, outside the corpus;
  old backups are not pruned automatically. Facts have no vector index, so the
  derived records are `fact_fts` only.

## Checks

`tests/test_fact_export_erase.py` — 37 properties: export with provenance,
history reason/superseded_by/intervals, forgotten rows with `is_deleted=1`,
determinism and filters; erase guards (`reason_required`, `scope_required`,
`confirmation_required` with counts and nothing deleted); confirmed erase
removes rows and FTS (`residual_fts == 0`, search empty), writes the backup
file with the erased rows and the audit note (count, reason, who); scope
isolation by subject and namespace, idempotent repeat; bait `backup_failed`
(nothing deleted) and soft `forget` unchanged; rights (`admin` vs `read`);
CLI/MCP/baseline declarations.
