# 19 · Search: the name channel, file-class weight, and reindex by code changes

Three changes shipped in **0.19.0**. Each one is measured on the same ten questions of an external C#
corpus, and each one has a number attached — including the variants that
failed and were dropped.

## The name channel

The RRF fusion ran between lexical (BM25/FTS5), vector and term channels. Symbol
names live in the graph and took no part in it, so two of the ten questions
missed **only** in `search`, while `symbol` returned the same file at rank 1:

| Question | `search` before | `symbol` | `entity_card` |
|---|---|---|---|
| where are the measurement limits | miss | `ComLimitPolicy.cs` rank 1 | rank 1 |
| where is the transposition | miss | `Transposition.cs` rank 3 | rank 1 |

Now the query words (plus their glossary translations) are matched against node
names in the graph; matched nodes become ordinary `SearchHit`s and enter the
same RRF as a fourth list. The evidence is treated as strong only when the word
appears in a **file name** and exactly **one** file has it: `limit` →
`ComLimitPolicy.cs`, `licence` → `LicencePolicy.cs`.

Every rule exists because a weaker version was measured and lost:

| Rule | Measured reason |
|---|---|
| a word shorter than 5 letters is ignored | `read` surfaced `ChannelReading.cs` and pushed Q04 from 2 to 3 |
| a symbol-name match without a file-name match gives no evidence | `instrument` ("прибор") found `ReportFactory`/`ReportInput`/`ReportLayout` and displaced the right answer |
| a file-name match counts only if one file matches | `report` lives in a dozen file names; the top three of them pushed `Form1.ReportBody.cs` from 6 to 9 |
| name hits enter the fusion offset by 2 rank positions | strong evidence, but not stronger than an exact lexical hit |
| weight 2.0 for a unique file name, 0.5 for the second word | at weight 0.7 the lead landed at rank 15 and helped nothing; at weight 1.0 with three nodes it displaced exact matches (mean rank 3.0 → 4.8) |

The answer carries a `name_channel` section: the words tried, the nodes taken,
and the reason for every refusal (`report` matches a dozen names — not evidence).

## File-class weight

Measured on the same ten questions: of the 100 slots in the top-10, 48 were code
and 52 were not — 27 Markdown, 15 run artifacts under `_work`, 4 golden `.txt`,
2 `.json`, 1 `.html`; and in 14 slots the non-code entry stood **above** the
correct answer. `doc_role` catches project documents, but a run artifact has no
role at all.

`lexvec.path_class_penalty` multiplies the score by the file class and names the
reason in `why`: `*.log` 0.35, Markdown/JSON/TXT/XML inside a run directory
0.45, JSON/TXT elsewhere 0.7. **Code inside `_work` is not penalised** — that is
where the unpacked sources of older versions live, and the answer to "what
differs between 1.62 and 1.93" is exactly there (Q05 of the set). The penalty is
by file class *inside* the run directory, never by directory.

## Reindex by code changes

The full-rebuild threshold used to count **all** changed files, although the
full rebuild exists for the property graph (CPG), which is built from code.
Editing twenty Markdown files therefore paid for a Joern run: on this corpus a
full revision took 868.8 s.

Now the threshold counts only changes that can alter the graph
(`watch.pending_changes` + `count_code_changes`): a file change counts if its
path is parsed by tree-sitter; an unknown change kind (`schema_change`,
`slice_boundary`) always counts; an empty or unreadable drift journal yields
"unknown" and the old rule applies — a full rebuild. A documentation edit now
takes 24.7 s (`reindex_mode: fast`, no Joern).

Client artifacts are out of the corpus as well: `.gigatool/**`, `.opencode/**`,
`opencode.json(c)`; MEDIA API tokens (`.media-api/**`) are excluded as a secret,
not merely as "not code".

## Result

| Metric | before | after |
|---|---|---|
| recall@1 | 2/10 | 4/10 |
| recall@3 | 4/10 | 5/10 |
| recall@5 | 6/10 | 9/10 |
| recall@10 | 8/10 | 9/10 |
| mean rank of a hit | 3.62 | 2.67 |
| non-code slots above the answer | 14 | 10 |

Per question: Q01 6 → 5, Q05 7 → 5, Q06 miss → 1, Q09 5 → 1; Q02, Q03, Q04,
Q10 unchanged; Q08 3 → 4 (its second expected file entered the top-5, which the
metric cannot see: it only counts the best rank).

## What did NOT work

* **Conditional vector-query expansion is unnecessary.** It was queued because
  expansion raised @10 and lowered @5. After the name channel and the file-class
  weight it became clearly positive: with it @1 4 and @5 9, without it @1 3 and
  @5 7. A condition would only complicate a rule that no longer needs fixing.
* **Q07 stays a miss, with a named cause.** `Transposition.cs` exists twice
  (`Sources/…` and `Source.15/…`, byte-identical), the canon rule picks the
  short path — `Sources/…` — while the benchmark expects `Source.15/…`; and the
  word appears in four different file names, so the "single file" rule does not
  take it. The text channels never see that file at all.

## Limits of the evidence

The rules were chosen on the same ten questions the result is measured on: this
is tuning, not an independent test. Two words, offset 2, weights 2.0/0.5 and the
0.35/0.45/0.7 multipliers are calibrated here and must not be carried to another
corpus without its own measurement. The second dataset is the quality loop
(`quality_suite`).

See also: [17 · C# semantics](17-CSharp-Semantics),
[18 · Terms and progress](18-Terms-and-Progress),
[11 · Benchmarks and limits](11-Benchmarks-and-Limits).

## Stage 3 (0.20.0): canon by project tree, exact identifiers

Two defects, both visible only because the measurement used the same ten
questions as before.

### The canon rule picked a copy from the root

`canon.py` chose the shortest path. Next to the project tree sat a byte-identical
copy:

```text
Sources/Transposition.cs          17 chars   ← declared the canon
Source.15/Transposition.cs        25 chars   ← declared a copy
```

So `symbol` ranked the copy above the canon (3 instead of 1), and the name
channel could not take the file at all: the word appeared in four file names and
none was "the only one".

The key is now, in order: the `canon:` pattern from the corpus config → **not a
run artifact** → **more files in the parent directory** (113 in `Source.15/`
against 11 in `Sources/`) → shorter path → lexicographic. A tie is still never
resolved by directory-walk order. The file-class rule moved into one module
(`src/ragraf/pathclass.py`), used by both the canon choice and the search
weight, because two copies of it would drift apart silently.

### Exact identifiers from the glossary never reached the search

The dictionary had `firmware → firmware, fw, ids: [VER_label]`, and the file
header says plainly: "ids — ready identifiers (exact names, not words)". In the
code they fell into the same word list and were filtered by the vocabulary of
name *words*: `ver_label` splits into `ver` and `label`, the string `ver_label`
is absent, and the identifier was dropped. The query "firmware version" went to
documentation — exactly the A/B failure of 30.11.2026.

Identifiers are now separated from words and matched as an **exact symbol
name** in the name channel, with the canon above copies and artifacts.

### Result: the same ten questions, two builds

Both builds on one index (`rev-0024`), one machine, one question set.

| Metric | 0.19.0 | after stage 3 |
|---|---|---|
| search, hits in the top 10 | 9/10 | **10/10** |
| recall@1 | 4 | **5** |
| recall@3 | 5 | **6** |
| recall@5 | 9 | **10** |
| recall@10 | 9 | **10** |
| mean rank | 2.67 | **2.50** |

Q07 "where is the transposition": miss → **rank 1**. No question got worse.

### Second set: the five A/B queries

`tools/bench_ab_queries.py` replays the five queries that failed on 30.11.2026
and measures the properties that failed, not "did it find a file".

| Property | 0.19.0 | after stage 3 |
|---|---|---|
| `search "bslc"`: canon present, copies do not fill the answer | canon first, 4 copies of 20 | same |
| `symbol SPIS_YSTR_MEGARON`: canon first | yes | yes |
| `search "версия прошивки"`: the answer is `VER_label`, not docs | docs, no `VER_label` | **`VER_label`, rank 1** |
| `callers OTHET_RIH`: no invented links | 0 of 0 | 0 of 0 |
| `search "политика разряда"`: `DischargePolicy` | rank 1 | rank 1 |

Exactly one row changed — the one that was fixed. The other four were closed
earlier (canon before copies in 0.14.2, the C# semantic layer in 0.17.0), and
the second set confirms that instead of restating it.

### What the second set is not

It is not independent in wording: the five queries come from the same
measurement the rules were checked on. Independence here is by question (none of
the ten is in it), not by corpus and not by author. A real test on another
corpus remains open.

## Stage 4 (0.21.0): channel parity and a cross-corpus check

### `ragraf_grep` and `--brief`: the "CLI first" promise, kept

`op_grep` — the exhaustive scan over the index text — existed in the facade and was
reachable only from the terminal: there was no `ragraf_grep` tool. A client
speaking MCP could not build a survey of "where does X occur", while one command
in a shell could. The tool is now declared in all three places (list, description,
handler), surface 103 operations / 110 tools.

The `brief` argument (service part stripped, facts kept, `brief_omitted` naming
what was dropped) was an argument of every MCP tool and was absent from the CLI.
One rule now lives in `src/ragraf/brief.py`; both channels call it.

### Tests are code, but not the implementation

On RAGRAF's own corpus the first hit for "where is the corpus checksum computed"
was `tests/test_evidence_floor.py`. A test suite repeats the words of the
implementation, so without a penalty it takes the top slots. The penalty is mild
(0.55) and the reason is printed with the hit: a test stays visible, because on
"how is this checked" the answer *is* the test. On the C# corpus the rule also
improved the order: recall@1 4 → 5, @3 6 → 7, mean rank 2.50 → 2.10.

### A symbol name is evidence of its own

The evidence floor (0.20.1) dropped hits found by the name channel:
`ComLimitPolicy.cs` does not contain the words "пределы измерений". Without the
fix the ten C# questions fell from 10/10 to 7/10; with it they are back at 10/10.

### Cross-corpus check: what transfers and what does not

Same rules, no value changed, ten questions per corpus, gold addresses taken from
the tree and its documentation.

| Corpus | `search` in top 10 | recall@3 | recall@5 | mean rank |
|---|---|---|---|---|
| C# corpus (where the rules were chosen) | **10** | 7 | 10 | 2.10 |
| RAGRAF (Python), `mode=auto` | 7 | 2 | 4 | 6.00 |
| RAGRAF, `mode=code` | 8 | **5** | **8** | 2.88 |
| MD.Scribe (PHP), `mode=auto` | 2 | 2 | 2 | 4.67 |
| MD.Scribe, `mode=code` | 3 | 2 | 3 | 2.67 |

Three measured causes, none of them a mystery:

1. **A Russian question against English identifiers.** "Where is the corpus
   checksum computed" matches dozens of `.md` and `tests/` files verbatim; the
   implementation is one (`src/ragraf/corpus.py:75`). `symbol corpus_hash`
   returns exactly that address first — the answer is in the index, in a
   *different channel*. `search` answers "what looks similar", `symbol` answers
   "where it is defined".
2. **A prose README beats code.** On MD.Scribe the top slots belong to
   `README.ru.md`: it describes the whole product in the same Russian words as
   the question, and the document role multiplier (0.6) cannot offset that.
3. **The evidence threshold depends on corpus language.** Measured: on RAGRAF
   (Russian comments) the floor lifts recall@5 from 1 to 4; on MD.Scribe (English
   identifiers) it lowers it from 4 to 2, because code hits do not contain the
   Russian words of the question.

What transfers without changes: the canon rule by project tree, the file-class
weight, the name channel (on MD.Scribe it produced both of its hits), the test
penalty.

Open follow-ups are named, not hidden: automatic mode routing (the queued
`query-modes-router`), and making `search_evidence_share` follow the corpus
language instead of being the constant 0.5.
