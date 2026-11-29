# invariant_list

The pinned set: statement, probe kind, origin, verdict, retired entries optionally.

| | |
|---|---|
| **Group** | [Invariants](16-Invariants) |
| **Edition** | pro — opens with a Pro licence |
| **Capability** | `invariant-pin` — the feature that carries this operation; the matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_invariant_list` |
| **CLI** | `ragraf query invariant_list` |

## Why it exists

An append-only set is only useful if it can be read as one: what is pinned now, what was retired, and what the last verdict was.

## What it solves

- See every pinned invariant with its probe kind and origin.
- Include retired entries deliberately (`include_retired`).
- Read the last verdict without running the probes again.

## Parameters

| Name | Type | Default |
|---|---|---|
| `include_retired` | `bool` | `False` |

## What it returns

The usual envelope: `ok`, `index_rev`, `capability`, `provenance` and the operation's own section. A
refusal is a named reason (`constraint_present`, `unverifiable_constraint`, `origin_missing`,
`outside_scope`), not a silent false.

Full description and limits: [16 · Invariants](16-Invariants).
