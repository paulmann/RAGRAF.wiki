# 46 · Ensure Missing Index — «индекс актуален» не значит «хранилищ нет»

> Ready after **0.32.0** (idea `ensure-missing-index-actual`). Modules
> `src/ragraf/watch.py`, `src/ragraf/ensure.py`; check
> `tests/test_ensure_missing_index.py` (20 properties).

## Why

Reproduced 23.12.2026 on a temp corpus: after deleting `.ragraf` the registry
still remembered `rev-0001`, `ensure` answered **`actual`** with the corpus
hash reason and created only `.ragraf/watch_fingerprint.json`, and the next
`search` failed with `IndexNotBuilt`. Cause: `watch.indexed_hashes` fell back
to the registry hash when the graph store was unavailable, and `watch.check`
compared the corpus hash with it without checking that the index storages and
a ready revision actually exist. The in-process freshness cache could also
outlive the deleted `.ragraf`.

## Rule

- `watch.storage_gap(cfg, rev_id="")` — empty only when `graph.sqlite` and
  `lexvec.sqlite` exist and the graph has a ready revision (`rev_id` or the
  latest ready one). Otherwise names the gap: «нет хранилищ индекса: …»,
  «ревизия … не найдена в графе», «в графе нет завершённой ревизии».
- `indexed_hashes` does not take the registry fallback while the gap is non-empty.
- `watch.check`: non-empty gap → expected hash cleared, note «индекс не создан:
  <gap>; требуется индексация»; `auto_reindex` forces a **full** rebuild
  (`forced=missing_storage`: fast mode expects existing stores and does not
  create a missing `lexvec.sqlite`); `auto_reindex=False` → stale. The cache
  is reused only when consistent with current storages; after a successful
  rebuild `fresh.indexed = True`.
- `watch.quick_check` returns `None` while the gap is non-empty.
- `ensure --no-index` with a gap → status `error` «индекс отсутствует: …»,
  never `actual`; with indexing it rebuilds and adds note «индекса не было: …».

## Measured (23.12.2026)

`tests/test_ensure_missing_index.py` 20/20: control create/actual; delete all
`.ragraf` → reindexed/created, note names «индекса не было», search works;
`--no-index` without storages → error; traps: only `lexvec.sqlite` removed,
only `graph.sqlite` removed, or only `rev` rows removed in the graph → rebuild,
not `actual`, search works after. `tests/test_ensure.py` 23/0,
`tests/test_watch_single_scan.py` 27/0.

Limits: `storage_gap` checks file presence and a ready revision, not every
table's integrity; `building` revisions are still not an index.
