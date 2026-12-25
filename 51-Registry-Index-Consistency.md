# 51 · Registry vs Index — accounting mismatch is visible

> Ready after **0.34.0** (idea `registry-index-consistency`). Modules
> `src/ragraf/ensure.py`, `src/ragraf/catalog.py`, `src/ragraf/mcp_server.py`,
> `src/ragraf/cli.py`; check `tests/test_registry_index_consistency.py`
> (26 properties).

## Why

The registry could silently disagree with the graph: `node_count=0` at 1855
nodes was a measured defect, counted runs can fail inside a try/except leaving
only notes, and `catalog`/`context` could name a revision the disk does not
have. Accounting must not cancel indexing, but it must be visible.

## What changed

- `ensure.registry_problems(category, cfg)` compares the registry entry with
  the latest `ready` graph revision: `rev_id`, `corpus_hash`, `file_count`,
  `node_count`, `edge_count`, `capability`.
- `EnsureOutcome` carries `catalog_status` (`ok`/`catalog_mismatch`) and
  `catalog_problems`; on mismatch `status="catalog_mismatch"`, reason keeps the
  original one plus «учёт разошёлся с индексом: …», problems are in `notes`.
  **Indexing is not cancelled**; `error`/`not_a_project` stay unchanged.
- `catalog.Entry` gets additive `catalog_status` / `catalog_note`; `ensure`
  persists `catalog_mismatch` + note on mismatch and clears to `ok` when fixed.
- `catalog.summary()` adds `last_run_at`, `last_trigger`, `catalog_status`,
  `catalog_note`; `ragraf catalog` prints the last run date/trigger and the
  accounting line for `catalog_mismatch`.
- `ragraf_context` compares the registry revision against disk:
  `catalog_consistency = {catalog_rev, disk_rev, mismatch, reason}`; mismatch
  adds a warning in `stale_warnings` suggesting `ragraf_ensure`.

## Measured (25.12.2026)

`tests/test_registry_index_consistency.py` 26/26: creation → `ok`; corrupting
`node_count`, `rev_id`, `capability`, `corpus_hash`, `file_count` → named
mismatch, registry marked `catalog_mismatch` + note, search still works;
restoring → `ok`; context mismatch + warning; `not_a_project` unaffected.
No DB schema change; surface counts 118/125/33 unchanged.
