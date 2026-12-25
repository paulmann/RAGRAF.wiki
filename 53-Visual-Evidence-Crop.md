# 53 · Visual Evidence Crop — a page, a sheet range, a slide, a table

> Idea `visual-evidence-crop`, 8/10, Enterprise. Operation `doc_crop` (tool
> `ragraf_doc_crop`, capability `visual-evidence`, importance 8). Module
> `src/ragraf/docvisual.py` (closed, excluded from the Community build);
> check `tests/test_visual_crop.py` (77 properties); document
> `docs/03_implementation/VISUAL-EVIDENCE.md`.

## Why

A `file:line` address is checkable for code and nearly useless for a table,
slide or scan: the value is visible only on the image. The document layer
already reads PDF, XLSX, PPTX and DOCX and addresses `path:page=N`,
`path:sheet=Name[!A1:C5]`, `path:slide=N`, `path:slide=N#table=M`,
`path:table=N`, `path:image` — it lacked a renderer and a crop.

## What `doc_crop` does

Same document-layer locator as `doc_get` (no second grammar). Coordinates come
from the render: it records cell/shape boxes, and the crop is a lookup by the
recorded bounds.

| Address | Returns | Renderer | Honest boundary (in `limits`) |
|---|---|---|---|
| `path:page=N` (PDF) | whole page; with `quote` — a crop around the rectangle found by `search_for` + 10 px margin; missing quote or no text layer (scan) — whole page with the reason | PyMuPDF (real rasterisation of the file) | dpi lowered to the 2400 px cap (named); quote not found / scan named |
| `path:sheet=Name[!A1:C5]` (XLSX) | the sheet is drawn from cell values; the renderer records every cell box; the range crop is the union of recorded bounds (+ row numbers, column letters) | Pillow + openpyxl (column widths from the file) | NOT the Excel engine: colours, fonts, formulas are not reproduced; 200×40 cell cap |
| `path:slide=N` (PPTX) | whole slide; with `quote` — around shapes where it is found; none — whole slide with reason | Pillow over python-pptx shape geometry | pictures not drawn (grey frame + count), groups not expanded, theme not reproduced |
| `path:slide=N#table=M` (PPTX) | crop of the slide table by its geometry | Pillow grid | grid over extracted rows |
| `path:table=N` (DOCX) | table as a grid over node rows | Pillow grid + python-docx | Word stores no page layout: rows grid only; `#para=` refused with `doc_get` hint |
| `path:image` | the image pixels (downscaled to 2400 px with reason) | Pillow | — |

Crop file: `.ragraf/crops/<sha20>.png` (state dir, outside `corpus_hash`);
key = sha256(rel|locator|quote|dpi|RENDERER_VERSION); repeated call returns the
same file and bytes. `inline=true` adds `data:image/png;base64,...`.
`doc_get` puts a hint in `extra.visual_evidence` for croppable addresses.

Refusals carry a machine code and a reason: `unavailable` (renderer library
missing), `not_found` (page/sheet/slide/table absent — the message names the
real count/list), `unsupported_form` (line, Word paragraph, slide notes,
archive member), `bad_range`/`too_large`, `bad_document`, `bad_locator`. On
non-Enterprise editions the edition wrapper answers `EditionRefusal` before any
render.

## Dependencies and surface

Optional extra `visual = [pymupdf>=1.24, pillow>=10]`; `openpyxl`,
`python-docx`, `python-pptx` come from `documents`. Surface after the addition:
119 operations, 126 MCP tools, 28 subcommands, 34 capabilities, fingerprint
`3cb8055c3f28`; contracts `doc_crop` and `ragraf_doc_crop` pinned by the owner.

## Checks

`tests/test_visual_crop.py` 77/77: recorded cell boxes lie inside the crop bbox
and the crop is smaller than the sheet; slide quote crop is smaller than the
slide; PDF crop bbox covers the `search_for` rectangle (dpi-scaled); scan and
missing quote fall back to the whole page with a reason; deterministic sha256;
crop write leaves `corpus_hash` unchanged; inline equals the file; renderer
absent (monkeypatch) refuses without an exception; community edition gets
`EditionRefusal` naming the capability and the required edition. Previous
suites: `test_documents_index` 13/0, `test_extractors` 36/0,
`test_cli_ops_dispatch` 31/0, `test_editions` 154/0.
