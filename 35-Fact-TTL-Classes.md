# 35 · Fact TTL Classes — how long a fact lives is a class, not a guess

> Ready after **0.27.0** (idea `fact-ttl-classes`, 7/10, capability
> `memory-facts`, Pro). Module `src/ragraf/facts.py`; operation `fact_store`;
> no new operations or tools (surface counts unchanged: 114 operations,
> 121 tools, 33 capabilities; fingerprint `cce7042dee62`).

## Why

A single `ttl_days` meant every fact had the same shelf life: a mood decays in
weeks, a biography should not vanish in a quarter, a rule never expires. The
class makes the shelf life explainable instead of a per-call invention.

## Closed set of classes

`TTL_CLASSES` (`src/ragraf/facts.py:59`):

| Class | Days | Meaning |
|---|---|---|
| `identity` | 0 | permanent (never expires) |
| `topic` | 90 | topic-level knowledge |
| `stance` | 180 | a position or preference |
| `tone` | 14 | a mood — short-lived |
| `link` | 365 | a link or reference |
| `rule` | 0 | a rule — permanent |

0 means no expiry. The table is data in the module, and the answer names the
class: an unknown class is refused with `bad_ttl_class` and the list of
classes (`src/ragraf/facts.py:283`), and nothing is stored.

## Precedence and the answer

An explicit `ttl_days` (including 0 — no expiry) overrides the class; without
`ttl_days` the class sets the deadline; without both the previous default of
0 applies. The store answer carries `ttl_class`, the resolved `ttl_days` and
`ttl_source` (`explicit` | `class` | `default`, `src/ragraf/facts.py:288-293`).
`fact_replace` without `ttl_days` does NOT extend the deadline — the same rule
as before — and with an explicit `ttl_days` recalculates it.

## Expiry only hides

`recall` hides expired facts and counts them in `expired_hidden`;
`include_expired=true` shows them with `expired: true`; the row count in the
table never changes. The storage schema is unchanged: the class influences
the computed `expires_at`, like `ttl_days` did.

## Where it is exposed

Operation `fact_store` (`src/ragraf/facade.py:6524`) gained `ttl_class`; CLI
`--ttl-class`; MCP `ragraf_fact_store` schema has `ttl_class` and passes
`ttl_days` as absent (None) rather than 0 when not supplied, so "not given" is
distinct from an explicit 0.

## Checks

`tests/test_fact_ttl_classes.py` — 19 properties: every class gives its own
`expires_at` (identity/rule → None); explicit `ttl_days` overrides the class
(including 0); unknown class refused and no row stored; expiration hides but
does not delete; `replace` keeps the deadline unless `ttl_days` is explicit;
empty class and no days keeps the previous default; negative `ttl_days` is
`bad_ttl` even with a class. Baits: explicit 0 against a class is permanent;
expired-by-class row still in the table.
