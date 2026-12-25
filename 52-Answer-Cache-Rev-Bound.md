# 52 · Answer Cache Rev Bound — a cached answer only for the same index state and build

> Ready after **0.34.0** (idea `answer-cache-rev-bound`). Code
> `src/ragraf/generate.py` (answer cache section) and `Facade.op_answer`
> (`src/ragraf/facade.py`); check `tests/test_answer_cache.py` (50
> properties).

## Why

`op_answer` rebuilt passages and called the model on every invocation.
`llm_cache` is addressed by prompt content and deliberately has no `rev_id`:
it survives revision rotation and does not know on which index revision and
build fingerprint an answer was obtained. The idea: the answer cache key
includes the index revision and the build fingerprint `(op, args, rev_id,
code_fingerprint)`; a hit is allowed only on the same state; a reindex
invalidates the whole cache; the response carries `cache {hit, key_rev,
age_s}`; the gain counts only if the output is byte-identical to the full
path.

## Rule

- **Key.** `generate.answer_cache_key(question, mode, limit, max_passages,
  rev_id, code_fingerprint)` → `sha256` of the canonical
  `{op:"answer", args:{question, mode, limit, max_passages}, rev_id,
  code_fingerprint, exact_only}`. Every field changes the key.
  `code_fingerprint` is `mcp_server.build_fingerprint()` (package content +
  version; an empty string if unavailable).
- **Exact keys only.** `exact_only=true` for a question with an identifier or
  literal (`routing.keys(question)["low"]` non-empty); the question text is
  raw, never normalized. There is no semantic matching in RAGRAF and none is
  added (named limit).
- **Storage.** `answer_cache(key PK, key_rev, code_fingerprint, response,
  created_at)` in `control.sqlite` (lazy `answer_cache_ensure`). The column is
  `key_rev`, not `rev_id`: the cache is not a document layer and does not
  enter the revision-table storage policy. The stored response is the full
  envelope without `cache`.
- **Invalidation.** `answer_cache_put` deletes rows of other revisions
  (reindex invalidates the cache as a whole); at most 200 rows, oldest
  evicted by `created_at`.
- **`op_answer`.** Before search and the model — `answer_cache_get`; a hit
  returns the stored `result/found/limits/stale_warnings/provenance` and
  extras (`mode`, `passages`, `search_found`, `served_context`,
  `faithfulness`, `llm`); only `cache {hit:true, key_rev, age_s,
  exact_only}` differs; no model or search call. A miss follows the normal
  path; only an accepted answer (`found` and `result.ok` with a non-empty
  answer) is cached — a model refusal is not. A cache read/write error is a
  miss (`cache.hit=false`, `cache.error` named on write failure) and never
  breaks the answer. Both paths carry `cache = {hit, key_rev, age_s,
  exact_only}` (`age_s: null` on a miss).

## Measured (25.12.2026)

`tests/test_answer_cache.py` 50/50: the key is deterministic and changes on
every field, `exact_only` for an identifier question and a quoted literal;
storage: put/get, `age_s = now − created_at`, `cache` not stored, unknown key
→ None, a write of another revision deletes old rows, the row limit evicts
the oldest, broken JSON → None; facade with FakeLLM (temp corpus, enterprise
licence): a miss calls the model once, a hit does not call it and
canonical(response without `cache`) equals the miss byte-for-byte; baits:
another question / limit / max_passages / mode → miss, identifier question →
`exact_only=true`; reindex (edit file + `Indexer(mode="fast")`) → new
revision, miss, model called again, cache holds only new-revision rows;
model refusal is not cached; a broken cache row → miss and full path, hit
works again after healing. `tests/test_generate.py` (incl. served-context)
stays green; `surface_gen --check` 118/125/28/33 fingerprint
`d755c035b7da`, clean.

Limits: no semantic cache (exact keys only, `exact_only` names strictness);
`llm_cache` is unchanged (content-addressed prompt cache; `answer_cache` is
the upper layer by op/args/rev/build); the cache stores the model answer as
is — byte equality means the hit returns exactly the full-path output saved
on the miss; `age_s` is wall-clock and excluded from comparisons.
