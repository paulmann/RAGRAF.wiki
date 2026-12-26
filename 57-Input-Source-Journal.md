# 57 · Input Source Journal — the revision and hash of what was read

> Idea `input-source-in-intent-record`, 7/10 (Pro-уровень задачи, механика —
> журнал вызовов). Module `src/ragraf/telemetry.py` (`usage_call.input_source`,
> `input_source_calls`) and `Facade._input_sources` (`src/ragraf/facade.py`);
> check `tests/test_input_source_journal.py` (25 properties); document
> `docs/03_implementation/INPUT-SOURCE-JOURNAL.md`.

## Why

A third dimension of the call record besides protocol (what was asked) and
effect (what came back): **what was read**. Without it a replay shows that the
tool answered, but not what the agent saw. The record of intent must carry the
document id, its revision and its hash — «on what source revision was the call
based». RAGRAF answers with a revision and now hands it into the call trace.

## Format

`usage_call.input_source TEXT` (control.sqlite) — JSON; NULL/empty means «no
paths» or an old row («not recorded», not an error):

```json
{"rev_id": "rev-2161", "corpus_hash": "…", "count": 2, "unresolved": 0,
 "truncated": false,
 "docs": [{"path": "src/ragraf/facade.py", "sha256": "…",
           "rev_id": "rev-2161", "in_index": true}]}
```

- document id — a path actually issued in the answer (`path`/`source_path`/
  `doc_path`, walk depth 6, duplicates collapsed, order as issued);
- revision — the envelope's `rev_id` and `corpus_hash` of the active revision;
- hash — `graph.file.sha256` of that revision (the source revision, not the
  current disk file);
- a path absent from `file` of the revision (neighbour corpus, not indexed)
  counts in `unresolved`, never passed off as a document with an empty hash;
- no paths (refusal, `found=false`, pathless op like `catalog`) → NULL; the
  source is not invented;
- ceiling: 25 documents (`MAX_INPUT_DOCS`) and 4000 chars of JSON
  (`MAX_INPUT_SOURCE_CHARS`), `truncated=true` when hit.

Collected in `Facade._input_sources` from `Facade._record` before
`Telemetry.record` (a collection error never takes the record or the answer).
`Telemetry.summary` reports `input_source_calls` (like `served_context_calls`).
Only paths, revision and sha256 go into the journal — never document contents
or call arguments.

## Surface and checks

Surface unchanged: 120 operations, 127 tools, 34 capabilities, fingerprint
`67323cb169ae`. `tests/test_input_source_journal.py` 25/25: a temp corpus of
33 files, `search`/`symbol`/`live_read` write `rev_id`/`corpus_hash` and docs
with sha256 equal to the disk file and `graph.file.sha256`; `found=false` and
`catalog` → NULL; duplicates collapsed, repeat deterministic; the 25-document
ceiling, `unresolved` for an unknown path; `input_source_calls` counts calls
with a source and ignores calls without; tailing migration on an old base
(old row NULL, new row carries the source, summary counts 1); document text
never lands in the journal.
