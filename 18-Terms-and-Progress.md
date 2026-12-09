# 18 · Russian questions, English identifiers, and index progress

> Two additions of release 0.18.0. One answers “why does a question in words
> find only documentation”; the other answers “is the reindex running or stuck”.
> Both were measured on the same ten-question set.

## 1. Where the term gap actually was

The FTS tokenizer already splits identifiers: `DischargePolicy` is indexed as
`discharge`, `policy` and `dischargepolicy`. So the English side was never the
problem — a “big dictionary of C# terms in English” is not needed.

The gap was the other direction: **a Russian word never became an English one**.
The query «политика разряда» produced the tokens `политика`, `разряда`, and the
lexical channel honestly found them — in documentation. The class
`DischargePolicy` was not found at all.

## 2. Three layers, each with a job

| Layer | Knows | Source |
|---|---|---|
| core | general technical vocabulary: проверка → check/validate, предел → limit, порт → port | `src/ragraf/data/glossary-ru.yaml` |
| language sections | what a language names its own way: C# свойство → property, PHP подключение → include, CSS отступ → padding | same file, entries with `lang` |
| learned pairs | project vocabulary: «политика/разряд» → discharge/policy | `termlearn.py`, from doc comments at index time |

Why not one dictionary per language: the English side is already tokenized, so a
per-language copy would be six divergent copies of the same words. A language
section is needed only where a Russian word means **different** things (CSS
«отступ» is `padding` or `margin`; Perl «хэш» is a data structure, not a function).

Why learn instead of only curating: nobody writes a dictionary per project. But
the link already lies in the code — in the symbol description. A measured corpus
has 1 537 doc blocks; above `DischargePolicy` it says «Политика разряда».

## 3. Precision guard — without it, expansion hurts

Expansion is filtered by the **corpus identifier vocabulary** (all node names and
their words). A word is added only if it really occurs in this code. Otherwise
«лицензия» → `license` would pull documents in a project with no such identifier
at all.

Two more guards: the corpus **languages** (the CSS section is not applied to a C#
corpus) and the **channel weight** — terms are not appended to the query (that
would change the BM25 of the whole query), they enter fusion as a separate list.

## 4. The measured result — a negative one

With a live vector channel the term channel does not add hits and worsens rank:

| Term channel weight | Hits | Mean rank |
|---|---|---|
| 0.0 (off) | 7/10 | **3.4** |
| 0.3 | 7/10 | 4.3 |
| 0.5 | 7/10 | 4.6 |
| 0.8 | 7/10 | 4.9 |

Reason: the vector channel embeds a **semantic key** (`discharge policy`), so it
already carries the translation; a dictionary beside it duplicates the signal,
and a duplicate blurs the exact match. The first version of learned pairs also
added junk — «прибор → tests» (weight 38), «таблица → model/channel»; after a
stop-list of structural words (`test`, `helper`, `form`, `factory`, …) the junk
went away, but the rank did not improve.

Where there is no vector channel, the dictionary is the only bridge:

| Term channel weight | Hits | Mean rank |
|---|---|---|
| 0.0 | 6/10 | 5.3 |
| 0.8 | 6/10 | **3.3** |

So the rule is automatic: vector available → weight 0 (and this is named in
`limits`), vector unavailable → weight 0.8. The answer says which words were
added and where they came from (`terms_applied`: `glossary` or `learned`).

## 5. Structural signal: measured and rejected

Hypothesis: if two hits are connected by a graph edge (call, inheritance,
ownership), they confirm each other, and such a “nest” is more often the answer.
Checked on the same ten questions: top-30 hits, edges between their nodes counted,
result re-ranked by connectivity.

**7/10 before, 7/10 after.** The reason is visible in the data: most questions
have 0–2 edges between hits (Q02, Q03, Q06, Q07, Q09, Q10 — zero), far too sparse
to reorder anything. Nothing was implemented; the negative result is written down
so that it is not re-checked.

## 6. Index progress

While a rebuild runs, `status` used to say only “revision is not ready” — that is,
“running” was indistinguishable from “stuck”. The indexer now writes
`.ragraf/index/progress.json`:

```json
{ "stage": "ast", "files_done": 1677, "files_total": 1698,
  "percent": 98.8, "eta_sec": 0.7, "finished": false, "pid": 40564 }
```

`status` prints `идёт: ast 1677/1698 файлов 98.8% осталось ~1 с`; `locks` shows the
step under a live lock; `index_status` returns a `progress` block with a `live`
flag (pid alive **and** not finished, so a past run is never shown as current).

A stage without a per-file step (CPG, ~12 minutes on the project corpus) says its
name and no percentage — `идёт: cpg (…без шага по файлам)` — instead of freezing
at “ast 78 %”. A failed run closes progress too, with the reason: without that,
after a budget abort the file kept `finished=false` at 98.8 % and an agent would
wait forever.

Details: `docs/03_implementation/INDEX-PROGRESS.md` and
`docs/03_implementation/TERMS-AND-GLOSSARY.md` in
[paulmann/RAGRAF](https://github.com/paulmann/RAGRAF).
