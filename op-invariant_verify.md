# invariant_verify

Re-reading the WHOLE pinned set against the current state — not against a diff.

| | |
|---|---|
| **Group** | [Invariants](16-Invariants) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `invariant-pin` — the feature that carries this operation; the matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_invariant_verify` |
| **CLI** | `ragraf query invariant_verify` |

## Why it exists

The question is not "did this change break something" but "does the state still satisfy everything I once promised". A diff cannot answer that.

## What it solves

- Check symbol existence, an edge with direction, the corpus checksum, a declared script, or an honest manual probe.
- Get `hold` / `partial` / `broken` / `empty` with a deterministic digest.
- See why a probe is `unverified` instead of `hold` when the index is stale.

## Parameters

| Name | Type | Default |
|---|---|---|
| `reindex` | `bool` | `False` |
| `record` | `bool` | `True` |

## What it returns

The usual envelope: `ok`, `index_rev`, `capability`, `provenance` and the operation's own section. A
refusal is a named reason (`constraint_present`, `unverifiable_constraint`, `origin_missing`,
`outside_scope`), not a silent false.

Full description and limits: [16 · Invariants](16-Invariants).
