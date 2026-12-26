# 54 · Answer Budget — a declared token ceiling and visible spend for read operations

> Idea `answer-budget`, 7/10. Module `src/ragraf/budget.py`; facade wrapper
> `Facade._install_budget` (`src/ragraf/facade.py`); measurement
> `tools/measure_answer_budget.py` over `tools/data/answer_budget_ragraf.json`;
> check `tests/test_answer_budget.py` (74 properties); document
> `docs/03_implementation/ANSWER-BUDGET.md`.

## Why

The price of an answer was known only after the fact from the token-economy
measurement (`search` 878, `symbol` 1 458, file dump 18 995 tokens per
question). An agent could not see the cost before a call or choose a cheaper
channel consciously.

## What is declared

Five read operations declare a token ceiling (`tiktoken`, `o200k_base`) and
return `budget {limit, used, truncated, reason}` with the result:

| Operation | Ceiling | Measured max | Measured mean | Normal call of the set |
|---|---:|---:|---:|---|
| `search` | 5000 | 4775 | 3644 | `op_search(query)` — limit 20 |
| `symbol` | 1000 | 527 | 322 | `op_symbol(name)` — limit 20 |
| `code` | 1500 | 1280 | 561 | `op_code(name)` — limit 5 |
| `callers` | 3500 | 3435 | 1344 | `op_callers(fqn)` — limit 200 |
| `live_read` | 6000 | 5592 | 4330 | `op_live_read(path)` — 400-line window |

Ceilings are **measured, not eyeballed**: `tools/measure_answer_budget.py`
calls the five operations with their normal parameters on a fixed set of ten
questions about the RAGRAF corpus and counts tokens of the JSON result; the
ceiling is the measured maximum rounded up to 500 (`budget.derive_limit`). The
normal path stays under the ceiling; only abnormal output (dozens of hits in
one list, a huge function body, a hub's callers, a read without a line window)
is trimmed. `--check` verifies the declared ceilings against the measurement.

## Field and rule

`budget` — `limit`, `used` (tokens of the JSON `result` the agent receives),
`truncated`, `reason` (empty if not truncated), `method`
(`tiktoken:o200k_base`, or `approx:chars/4` without tiktoken), and when
truncated `kept`, `omitted`, `omitted_unit`, `rest`.

Truncation is deterministic and by rank: the result is an exact **prefix** of
the full answer (list of `search`/`symbol`/`code`, `items` of `callers`,
leading lines of `live_read` text); tail items are dropped and no element is
ever cut in the middle. The boundary is found by binary search over prefixes,
so repeating a call gives the same `kept`/`omitted`/`used`.

Boundaries:

- one element larger than the ceiling is shown whole (`used > limit`) and the
  reason says so;
- `full=true` / CLI `--full` lifts the ceiling (`truncated=false`);
- an `answer_mode` answer is never cut;
- a refusal (`found=false`) carries `used=0`, `truncated=false`;
- `callers` keeps the full `count`; `live_read` keeps `requested`;
- a token-counting error does not take the answer — it is named in `limits`.

The wrapper is installed after the freshness guard and before the edition
gate; `Facade(..., budget=False)` turns it off for measurement and checks.
Surface: 119 operations, 126 tools, 28 subcommands, 34 capabilities,
fingerprint `ef63997a1f16`; contracts `full` pinned by the owner.
