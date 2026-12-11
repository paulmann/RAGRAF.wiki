# 22 · Query Router — name the mode before the call

> Introduced in **0.23.0**. Operation `route_question`, tool
> `ragraf_route_question`, capability `query-router` (enterprise, importance 9/10).
> Module `src/ragraf/routing.py`.

## Why

`search` has modes (auto/code/docs/themes) and the document layer has levels
(local/global). An agent picks them blind, and the choice shows up only in the
result: "where is X defined" drags documents, "how is the feature built" gets
five chunks with no graph. The router names the choice **before** the call and
explains it.

## Rules (deterministic, no model)

| Mode | Signal | Plan |
|---|---|---|
| `naive` | quoted literal, hex, "exact match" request | `grep` → `search` |
| `local` | code identifier (`stable_id`), "where / in which file", "who calls" | `symbol` → `callers` → `search(code)` |
| `global` | "how is it built", "architecture", "subsystem", "across the repo", long question without an identifier | `repo_map` → `communities` → `search` |
| `hybrid` | no clear signal | `search` (+ `symbol` with an identifier) |

Order settles disputes: a quoted literal is `naive` even next to "where is
defined"; a leading "где" ("where") is `local` even when the question is long.
The response carries `reasons` — which word decided — and two key levels
(`keys.low`: identifiers/literals/numbers, `keys.high`: concepts). The router
does **not** execute: it names a plan, and the facade verifies every named
operation exists.

## Measured (2026-12-11)

Rank of the first expected file in `search` with the routed mode versus `auto`:

**RAGRAF (10 questions)**

| | found | @1 | @3 | @5 | mean rank |
|---|---|---|---|---|---|
| auto | 7 | 0 | 0 | 3 | 7.43 |
| routed | 7 | 0 | **4** | **7** | **3.14** |

Better on 7 of 10, worse on none.

**CONBAT (10 questions, C#)**

| | found | @1 | @3 | @5 | mean rank |
|---|---|---|---|---|---|
| auto | 10 | 5 | 7 | 10 | 2.20 |
| routed | 10 | 5 | **10** | 10 | **1.60** |

Better on 3, worse on none. The 0.21.0 baseline was `10/10, @1 5, @3 7, @5 10,
mean 2.10`; the router lifts @3 to 10 and the mean rank to 1.60.

## Limits

- Rules are word heuristics: a question without signals stays `hybrid`, and the
  response says so with confidence 0.5.
- Document modes are only named (`docs: true`); the router does not read the
  document layer.
- Two question sets were measured; the third corpus (PHP, MD.Scribe) was not —
  transfer is a separate idea (`validate-on-another-corpus`).

## What remains

1. Executing the plan in one command (`route_question --apply`), stopping at the
   first sufficient step.
2. Document modes as first-class `search --mode` values.
3. Verification on a third corpus.
