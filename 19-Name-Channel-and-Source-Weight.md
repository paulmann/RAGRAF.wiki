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
