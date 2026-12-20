# 40 · Served-Context Journal — what actually reached the prompt

> Idea `served-context-journal` (21.12.2026, enterprise extension of
> `answer-generation`; no new capability: 114 operations, 121 tools,
> 33 capabilities, fingerprint `1bfaad2e8393`). Document
> `docs/03_implementation/ANSWER-LAYER.md` §8.

## Why

A search hit list does not tell whether a document was lost at the top-k
boundary (retrieval) or was in the prompt and ignored (generation). The answer
now says what it saw.

## What is recorded

`answer` carries `served_context` in the envelope and writes the same JSON to
the call journal (`usage_call.served_context`, catch-up column). For every
search hit **before** truncation to passages: `rank` (position in the hit
list), `score`, `chunk_id`, `path`, `start_line`, `end_line`; plus `in_prompt`
and `cut`:

| `cut` | Meaning |
|---|---|
| `""` | the passage block is in the prompt in full (`in_prompt=true`) |
| `prompt_chars` | selected, but trimmed by `MAX_PROMPT_CHARS` (or did not fit at all) |
| `max_passages` | there was a passage, but the `max_passages` slice did not take it |
| `passages` | never became a passage (no chunk text or no address, or `passages_from_hits` limit) |

`generate.context_trace` computes the trace from the same blocks
`build_prompt` renders (`_passage_block`), so the answer describes the prompt
the model really received.

## Where

- `src/ragraf/generate.py` — `_passage_block`, `context_trace`;
- `src/ragraf/facade.py`, `op_answer` — `env.extra["served_context"]` (top
  level of the envelope, not the answer body); `_record` stores its JSON in
  `CallRecord.served_context`;
- `src/ragraf/telemetry.py` — `CallRecord.served_context`, catch-up `ALTER
  TABLE usage_call ADD COLUMN served_context TEXT` (old rows stay NULL —
  "not recorded"), and `served_context_calls` in the `usage` summary.

## Discipline

The prompt and the answer validation are unchanged; plain `search` does not
fill the column; without an enterprise licence (community) `answer` refuses as
before — the trace is neither built nor written.

## Checks

`tests/test_generate.py` — 103 properties (103 OK): `context_trace` unit
(5 hits with scores, `max_passages=2` → ranks 1..5 kept, ranks 3+ cut
`max_passages`; hits without text `cut=passages`; a long question trims
passage 1 partially and drops passage 2, both `cut=prompt_chars`), a sandbox
answer through `Facade(telemetry=True)` with a signed enterprise licence and a
stub model (envelope trace == journal JSON; `search` writes no column; a
community facade gets the edition refusal and adds no served-context row), and
a catch-up migration of an old `usage_call` table (column added, old row alive
with NULL, `served_context_calls == 1`).
