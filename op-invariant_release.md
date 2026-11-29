# invariant_release

First half of unpinning: the constraint is gone from the system, with reason and place.

| | |
|---|---|
| **Group** | [Invariants](16-Invariants) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `invariant-pin` — the feature that carries this operation; the matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_invariant_release` |
| **CLI** | `ragraf query invariant_release` |

## Why it exists

Removing a constraint is a decision, not an edit: it deserves a reason and a place, recorded before the entry leaves the set.

## What it solves

- Name the reason and the place where the constraint was removed.
- Keep the pin in place until the absence is proven: `unpin` needs this half.
- Leave a journal entry for the reader who asks why the set shrank.

## Parameters

| Name | Type | Default |
|---|---|---|
| `key` | `str` | `''` |
| `reason` | `str` | `''` |
| `anchor` | `str` | `''` |
| `agent` | `str` | `''` |

## What it returns

The usual envelope: `ok`, `index_rev`, `capability`, `provenance` and the operation's own section. A
refusal is a named reason (`constraint_present`, `unverifiable_constraint`, `origin_missing`,
`outside_scope`), not a silent false.

Full description and limits: [16 · Invariants](16-Invariants).
