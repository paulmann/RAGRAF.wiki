# 24 · Rule Transfer — do the search rules survive another corpus

> Measured 13.12.2026, no settings changed. Idea `validate-on-another-corpus`
> (8/10). Document: `docs/03_implementation/CROSS-CORPUS-TRANSFER.md`.

## The question

Every search rule — term-channel weight, name channel, file-class weight, canon
by parent density — was tuned on one corpus (C#, CONBAT). Are those rules
portable, or was the tuning fitted to one tree?

## How it was measured

A third corpus: **MD.Scribe** (PHP 8.4, 12 questions), with a different language,
a different author and different subsystem names. The questions were written
**before** the run: a Russian question, the query an agent would send, and the
expected file path. All twelve expected paths were checked to exist in the tree
before the bench ran — none was taken from search output. The same run also
re-measured the reference corpus (C#) and RAGRAF itself.

## Numbers

| corpus | mode | hits | @1 | @3 | @5 | @10 | mean rank | non-code in top-10 | non-code above the answer |
|---|---|---|---|---|---|---|---|---|---|
| CONBAT (C#, reference) | search | 10/10 | 7 | 9 | 10 | 10 | 1.60 | 22 | 3 |
| RAGRAF (Python) | auto | 7/10 | 0 | 0 | 5 | 7 | 5.43 | 58 | 15 |
| RAGRAF (Python) | code | 9/10 | 0 | 4 | 9 | 9 | 3.44 | 0 | 0 |
| MD.Scribe (PHP) | auto | 6/12 | 5 | 6 | 6 | 6 | 1.33 | 42 | 2 |
| MD.Scribe (PHP) | code | 6/12 | 6 | 6 | 6 | 6 | 1.00 | 0 | 0 |

## What transfers

**Ranking.** When the answer is found, it is usually first: mean rank 1.00–1.33
on MD.Scribe, 1.60 on C#. Candidate ordering is not tied to the corpus language.

**File-class weight.** In `code` mode non-code in the top-10 is zero on both
non-C# corpora (42 and 58 in `auto`), and no document outranks the answer. "Code
beats documentation in a question about code" transfers.

## What does not, and why

**The term channel is bound to the language of the corpus text, not to a
setting.** MD.Scribe's sources contain **zero Cyrillic characters** (measured per
file: `src/Core/AuditLog.php` 0, `src/Markdown/RenderCache.php` 0,
`src/Markdown/MarkdownEngine.php` 0, `src/Files/RevisionService.php` 0,
`src/Api/ApiKeyAuth.php` 0, `src/Files/WikilinkResolver.php` 0). The queries are
Russian. With no shared tokens the lexical channel is silent and answers come
from the vector channel: for "защита csrf токен формы" the hit is
`src/Core/Csrf.php` at score 30.08 with `vector_used: true`.

So the six misses are not a wrong weight — there is no surface to match on:

| question | what came back | why |
|---|---|---|
| S01 Markdown engine | nothing | Russian terms, the file is English-only |
| S04 audit log | `src/Core/Logger.php` | "журнал" fits a logger, "аудит" appears nowhere |
| S05 revision history | `src/Core/Version.php` | "ревизи" absent; `revisions` lives in a template |
| S06 wikilink resolver | `.../Node/Wikilink.php` | the right subsystem, the wrong member |
| S07 API key check | `src/Core/Request.php` | "ключ" is Russian, `ApiKeyAuth` is not |
| S09 HTML cache | nothing | "кеш" is Russian, `RenderCache` is not |

**Our own corpus is no exception.** On RAGRAF — Russian comments *and* Russian
documents — `auto` finds 7/10 but at @1 0 and mean rank 5.43: answers exist, deep,
because documents are longer and more numerous (58 non-code fragments in the
top-10, 15 of them above the answer). `code` mode gives 9/10, @5 9, non-code 0.
The document-role correction works; "documentation wins by volume" is a corpus
property it softens, not removes.

## Conclusion

1. The rules are not fitted to C#: ordering and file-class weight carry over.
2. The fragile part is **vocabulary**: term and name channels work only when the
   query language matches the corpus text. On a foreign-language corpus search
   lives on the vector channel, and the miss looks like "the rules are broken".
3. The lever to pull is translating the query into corpus terms
   (`term-map-query-expansion`), not re-tuning weights: weights cannot help a
   corpus that does not contain the words.

## Limits

- Three corpora, 10–12 questions each, one question author (me) — a named, not
  removed, weakness of the set.
- The ground truth is one file per question; a neighbouring file of the same
  subsystem counts as a miss.
- Embeddings are multilingual MiniLM; another model changes the cross-language
  half of the result.
- Only `search` was measured; `symbol`, `callers` and `impact` were not run on
  MD.Scribe.

## Reproduce

```powershell
python tools/bench_corpus_questions.py -p config/md.scribe.yaml `
    --questions .work/bench-questions-scribe.json --mode auto --label scribe-auto
python tools/bench_corpus_questions.py -p config/md.scribe.yaml `
    --questions .work/bench-questions-scribe.json --mode code --label scribe-code
python tools/bench_csharp_queries.py -p config/conbat_bsl_wizard_1_91.yaml `
    --label csharp-check
```

The tools only read the index; no corpus setting was changed by this run.
