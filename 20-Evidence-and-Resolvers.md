# 20 · Evidence and Resolvers — what counts as a proven link

> Two layers that decide **what the index may claim**: the passage evidence
> floor (0.20.1) and the external-node call resolver (0.21.1). Both follow one
> rule: a link is shown with its kind, never dressed up as proof.

## 1 · Passage evidence floor (`src/ragraf/evidence.py`)

RRF fusion answers "what comes first", not "does the corpus contain an answer":
the first place goes to any query. The floor adds an absolute check — a passage
survives only with evidence:

1. a **code identifier** from the question (`stable_id`, `record_index_run`)
   appears in the passage text or path;
2. a **file name** from the question appears in the passage path;
3. the **share of the question's meaningful words** in the text is at least
   `search_evidence_share` (0.5 by default);
4. cosine at least `search_evidence_floor` — off by default (0).

Empty after the floor is `found=false` with the reason "no evidence…", not
top-5 noise. The response carries an `evidence` block: passages tested,
survivors, and what proved each survivor.

Measured on rev-1785 (six real questions, four empty): cosine **does not
separate** — an empty query scored 0.627, a real one 0.658; word share does:
empty 0.00–0.33, real 0.50–1.00. Live check: real 6/6 kept, empty 4/4 refused.

Two corrections, both measured: a hit from the **name channel** is evidence by
itself (`ComLimitPolicy.cs` never contains "пределы измерений"), otherwise the
CONBAT set fell 10/10 → 7/10; a hit containing a **dictionary translation**
("прошивки" → `firmware`) is evidence too, otherwise the second formulation in
`test_synonyms` disappeared.

## 2 · External-node resolver (`Indexer._resolve_external_nodes`)

The old resolver understood only **string** stubs `@ext:method:%` (the PHP path).
Languages where a call produces an **`external` node** (Python and others) were
never resolved: 80 794 edges pointed into stubs while proven cross-file `calls`
numbered 6 across 1 100 files.

The second pass resolves a stub by a **unique name** — the symbol is declared in
exactly one file. Ties (359 names) stay unresolved: choosing one of two would be
a guess. The edge is `calls_heuristic` with `evidence_kind=name_inference` and
confidence 0.6 (the same value the string resolver uses for a single candidate;
0.4 would stay below the `callers` threshold of 0.5). The original stub edge is
kept — it is the proof that the target was not found.

Measured on rev-1825: **17 682** derived cross-file links (was 0 derived, 6
proven); 55 917 stubs remain unresolved, 16 237 names are ties. `callers` for
`src/ragraf/util.py:stable_id` returns 42 links instead of an empty list and
still says `proven=false`.

## 3 · Communities now have a signal

`communities mode=graph` used to refuse: `MIN_PROVEN_EDGES` counted only proven
links. The gate is now `MIN_EVIDENCE_EDGES` — proven plus derived — and the
partition runs on a pruned graph (top-5 neighbours; reports still use the full
graph). Measured: without pruning two blobs of 480 and 201 files; with it
364 / 236 / 81. Levels 127 → 122 → 121 over 812 files, cohesion 0.64–0.74, and
every community carries `basis=derived` plus a limit line naming the basis.

The honest ceiling: proven cross-file links are 0 in this revision, so the
clusters are named, not proven. Subsystem separation needs resolution by type
(the C# semantic layer) or the directory hierarchy (`mode=paths`).

## 4 · What did not change

The baseline table is unchanged: C# corpus 10/10, recall@1 5, @3 7, @5 10,
mean rank 2.10; five A/B queries identical; RAGRAF 6/10, @5 4, mean rank 5.83.
A resolver that adds links the ranking does not read cannot move those numbers —
and exactly that was verified.
