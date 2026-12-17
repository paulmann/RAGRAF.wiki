# 32 · Term Map Auto — transliteration and identifier splitting

> Continuation of `term-map-query-expansion` (ready after **0.24.0**). Module
> `src/ragraf/synonyms.py`; check `tests/test_synonyms.py` (26 properties).

## Why

The manual `synonyms.yaml`, the learned pairs (`termlearn.py`) and the glossary
covered common and documented terms, but the card's remainder was open: an
automatic dictionary from symbol names, camelCase/snake_case splitting and
transliteration. A corpus whose identifiers are written in transliterated
Russian (e.g. `ProverkaZapisi`, `proverka_zapisi`) stayed a blind spot for a
Russian query.

## What changed

- `split_identifier(name)` — camelCase/snake_case via the project's single
  rule `util.split_words` (`DischargePolicy` → discharge, policy).
- `translit_ru(text)` / `translit_latin_to_ru(word)` — fixed language tables
  (`ж→zh`, `х→kh`, `ц→ts`, `ч→ch`, `ш→sh`, `щ→shch`, `ю→yu`, `я→ya`, `ь/ъ`
  dropped; reverse with digraphs first).
- `build_auto_map(vocab)` — stem of the reverse-transliterated word → corpus
  identifier word (`proverka` → проверка → проверк).
- `auto_expand(query, vocab, auto_map, limit=4)` — only ADDS words, all inside
  the revision's name vocabulary:
  1. forward transliteration of a Russian query word if it is in the vocabulary;
  2. reverse map: Russian stem → corpus identifier words;
  3. joined transliterated words if present (`проверка записи` →
     `proverkazapisi` for `ProverkaZapisi`);
  4. Latin camelCase/snake_case tokens of the query are split into parts.
- Provenance: `terms_applied` entries `{"source": "auto", "rule":
  "translit"|"split", "match": [...], "add": [...]}`. Auto words also feed the
  name channel; the vector query is unchanged. Errors never break search
  (`limits`: «авто-термины недоступны»), `auto_map` is cached per revision.

## Measured (17.12.2026)

- `tests/test_synonyms.py` 26/26: transliteration, splitting, auto map, limit,
  vocabulary filter, camelCase token; live search «проверка записи» on a
  temp corpus with `ProverkaZapisi` / `proverka_zapisi` and **no**
  `synonyms.yaml` finds `src/proverka.py` and reports `source=auto`.
- §4a baseline: C# 10/10 (@1 7, @3 9, rank 1.6); A/B unchanged (0 invented
  links, `VER_label` rank 1, `DischargePolicy` found); RAGRAF auto 7/10,
  code 9/10.
