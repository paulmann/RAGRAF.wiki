# 17 · C# semantic layer and process lifecycle

> Two changes that make the index answer questions it used to dodge:
> a **semantic layer for C#** (types, call receivers, inheritance, field access)
> and a **process lifecycle** that keeps Joern JVMs from outliving the run.
> Both were measured on an external C# corpus, not designed on paper.

## Why the layer exists

The A/B measurement of 30 November 2026 (`_ab/COMPARE.md`) showed that four of
five substantive queries against the index produced **no fact**:

| Symptom | What the index returned |
|---|---|
| `callers OTHET_RIH` | `stated=0`, 20 links “by name” at confidence 0.4 |
| `search "версия прошивки"` | documentation instead of `VER_label` |
| `search "bslc"` | 20 hits, all copies of run trees |

The first row is not a grammar problem. In C# a call has a **receiver**, and its
type names the target exactly. The generic tree walk only saw a method name, so
every call outside the same file degraded to a guess.

## What the layer builds (per file)

* **Types**: `class`, `interface`, `struct`, `enum`, `record` — with namespace,
  modifiers, base list and a full logical name `Namespace.Type`.
* **Members**: methods, constructors, operators, properties, events — with
  return type, parameter types, modifiers and `Namespace.Type.Member`.
* **Fields as their own nodes**. The generic pass silently dropped them: a
  `field_declaration` has no `name` field (the name lives in
  `variable_declarator`), so no symbol was created at all.
* **Edges**: `extends` / `implements`, `overrides`, `calls`, `instantiates`,
  and `references` for field access (`props.access = read|write`) and for types
  used in a signature (`props.via = type`).
* **Doc comment** (`/// <summary>`) attached to the symbol and written as a
  `docblock` chunk — this is the bridge between a Russian question and an
  English identifier.
* **Control-flow summary** (`props.cf`): counts of `if`, loops, `switch`, `try`,
  `throw`, `await`. Counts, not a flowchart — the tree cannot know which branch
  runs.

### Receiver resolution

| Form | Source of the type | Confidence |
|---|---|---|
| `M()` | enclosing type (implicit `this`) | 0.9 → `stated` |
| `this.M()` / `base.M()` | owner / first base | 0.9 |
| `local.M()` | type of the local or parameter | 0.7 → `stated` |
| `field.M()` | type of the field or property | 0.7 → `stated` |
| `Type.M()` | type name (capitalised), declared in another file | 0.7 → `stated` |
| `var x = Get(); x.M()` | **not inferred** | stays `@ext:method:` → 0.4 `derived` |

The last row is the honesty boundary: without type inference the result type is
unknown, and a guess must not look like a fact.

## Cross-file binding

`indexer._resolve_csharp_members` builds three maps over the revision (full
name → nodes, short type name → nodes, `(type, member)` → nodes) and picks a
target in this order:

1. declaration in the **same file** as the edge — in one file a type name is
   unique, so this is a language fact;
2. exactly one candidate in the corpus;
3. exactly one **non-copy** (the `canon` map).

If none of these yields a single target, the edge stays a stub. Partial classes
and same-named types in different namespaces are equal; choosing one would be
invention.

Measured on the same external C# corpus (rev-0021): 46 862 edges bound; `calls` 7 832 → 50 485,
`calls_heuristic` 51 621 → 7 057.

## `entity_card` — one call instead of six

```text
entity_card --name DischargePolicy.DischargeCurrent
  method DischargePolicy.DischargeCurrent  Source.15/DischargePolicy.cs:70-70
  signature: public static float DischargeCurrent(float capacityTenthsAh, int mode)
  doc: Ток разряда, А. Первый аргумент — ёмкость в десятых долях ампер-часа.
  owner: DischargePolicy
  fields: 1   CurrentFactors (stated 0.9, read)
  callers: 7  Form1.cs:444, Form1.cs:572, Form1.cs:932, Form2.cs:985 … (stated 0.9)
```

The answer carries `identity`, `above` (owner, bases, overrides), `below`
(members, derived types, overrides), `uses` (calls, instantiations, field reads
and writes, types used), `used_by` (callers, references) and `counts`.
Every link names `provenance` and `confidence`; proven is never mixed with
inferred. When a name is defined in several files the card lists `candidates`
instead of picking one silently.

## Semantic key: what the vector encodes

The vector channel used to embed the whole chunk body, so a symbol name was one
line out of three hundred and its weight drowned. Now it embeds a **key**
(`semkey.py`): kind, name, the words of the name (`DischargePolicy` →
`discharge policy`), the file stem and the doc summary. Lexical search still
reads the full text.

Why it works — measured cosine of Russian queries against English identifier
words (`paraphrase-multilingual-MiniLM-L12-v2`):

| Query | Key | Cosine |
|---|---|---|
| политика разряда | discharge policy | 0.442 |
| проверка лицензии | licence policy check | 0.871 |
| выбор COM порта | COM port selection | 0.878 |
| пределы измерений | measurement limits | 0.917 |

Ranking changed with it: vector weight 0.6 → 1.0 (the channel now measures
meaning, so muting it made no sense) and a **document-role prior** — plans,
reports, changelogs and notes go below code (0.6–0.65), specs and references
barely move. A document never disappears from the answer.

Measured on the ten reference questions (`tools/bench_csharp_queries.py`):

| State | `search` hits |
|---|---|
| old index + old code | 3 / 10 |
| new index (keys + semantics) + old ranking | 4 / 10 |
| new index + new ranking | **7 / 10** |

## Process lifecycle: why JVMs piled up

On 9 December 2026 a diagnostic found **38 live `java.exe`** from
`.tools/jdk`, holding 33 GB of private commit. The machine ran out of memory,
the WMI service crashed and its repository was destroyed (`OBJECTS.DATA` —
0 bytes). From then on every `Get-CimInstance` answered “Out of memory” — and
the project's own cleanup enumerated processes through
`powershell.exe` + `Get-CimInstance`. The leak had broken the mechanism meant to
clean it up.

`taskkill /PID … /T /F` also answers `ERROR: Out of memory` on that machine, so
the kill path could not rely on it either.

What changed (`src/ragraf/proc_lifecycle.py`):

| Cause | Fix |
|---|---|
| Windows has no parent-child lifetime | Job Object with `KILL_ON_JOB_CLOSE` (`popen_in_job`) |
| `subprocess.run(timeout=…)` kills only `cmd.exe` | `cpg._run_capture` kills the tree on timeout and names the outcome |
| cleanup depended on WMI, and failed silently | tree from Toolhelp32, kill via `TerminateProcess`, failure recorded in `status.reason` |
| one shared JNA directory for all JVMs | unique `run-<pid>-<time>` per launch; `prune` never touches `jna-*` |
| four test suites × server × `-Xmx8g` | `JvmGate` — one slot per machine by default |
| `8g` requested per JVM | `default_heap_gb()` — a quarter of RAM, clamped to 2–8 GB |
| leak invisible | index report line `живых JVM после прогона: N` |

Verification: `tests/test_jvm_lifecycle.py` (27 properties, including a live
Joern server). After a full `check_all` and a reindex, `java.exe` count is **0**.

A side effect worth naming: with a server that actually starts and stops, the
CPG layer began to work on the project's own corpus — 8 906 calls confirmed by
Joern, `capability=full`, where the previous runs reported `degraded`.

## Adding another language

`docs/03_implementation/ADDING-LANGUAGES.md` in the repository is the checklist:
extension → format (`formats.py`), extension → language (`config.py`), language
→ profile (`extract/generic.py`), a probe test, and — if the language has call
receivers — a semantic module plus a full-name resolver. The C# module is the
reference implementation.

## Limits (stated, not hidden)

* No expression type inference: `var x = Get()` stays a guess at 0.4.
* No inter-procedural data flow: that is CPG, not a tree.
* Control-flow summary is counts, not a flowchart.
* External types (`List`, `Font`, `Form`) stay stubs: their code is not in the
  corpus.
* The broken WMI repository cannot be repaired from code: it needs an
  administrator (`winmgmt /salvagerepository`, then a reboot).
