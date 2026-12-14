# 26 · Recheck Before a Write — the live file against the active revision

> Point release candidate after **0.24.0**. Operation `recheck`, tool
> `ragraf_recheck`, capability `recheck-source` (enterprise, importance 8/10).
> Module `src/ragraf/recheck.py`; check `tests/test_recheck.py` (20 properties).

## Why

A write checked against the query confirms the write — but when the query itself
was built from a stale index snapshot, the check confirms something stale and
still looks like a double check. Before acting, verify the **source** rather than
another view of the same cache.

## What changed

`recheck` reads the file from disk (sha256 of bytes, **no cache**) and compares
it with `file.sha256` of the active revision. Claims of the form
`path:line|needle` are checked against the text read right now, not against
index chunks.

| Path verdict | Meaning |
|---|---|
| `fresh` | live sha256 equals the value recorded in the revision |
| `stale` | the file changed after indexing |
| `missing` | the file is not on disk |
| `not_indexed` | the file is absent from the active revision |
| `unreadable` | the file cannot be read (reason named) |

| Claim verdict | Meaning |
|---|---|
| `ok` | file is fresh, line exists, needle is on that line (case-insensitive) |
| `stale_source` | file is stale — the claim is **not confirmed**, even if the needle is still there |
| `line_missing` / `needle_absent` / `missing` / `not_indexed` / `bad_claim` | named reasons |

`verified=true` only when every path is `fresh` and every claim is `ok`. Otherwise
the response is `verified=false` with a limit naming stale paths and claims and
the advice: run `ensure` or `reindex`, re-read the source and rebuild the query.
The operation writes nothing and does not reindex.

```
query recheck --recheck-paths "src/ragraf/evidence.py,src/ragraf/recheck.py" \
              --claims "src/ragraf/evidence.py:1|CITATION"
```

## Measured (rev-1952, live corpus)

```
подтверждено: False
  fresh         src/ragraf/evidence.py
  not_indexed   src/ragraf/recheck.py   файла нет в активной ревизии
  needle_absent src/ragraf/evidence.py:1|CITATION  иголки нет в указанной строке живого файла
```

All three states were produced on the live corpus: a new file not yet in the
revision, a needle not on the named line, and `verified=false` with advice.

## Limits

* Between the sha256 check and reading the line the file can change (TOCTOU);
  a second `recheck` right before acting is cheap, and the operation does not
  forbid it.
* The needle is a case-insensitive substring of the line; morphology and
  paraphrases are not matched — this is "the statement is still there", not a
  semantic comparison.
* Paths are resolved under the corpus root: `..` or an absolute path outside the
  root is never read (`unreadable`, "путь вне корня корпуса").
