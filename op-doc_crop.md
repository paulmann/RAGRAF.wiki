# doc_crop

Visual evidence crop of a document: a PNG crop at the same document-layer address as `doc_get`.

| | |
|---|---|
| **Group** | [Documents](04-Operations-Reference#documents) |
| **Edition** | enterprise — opens with an Enterprise licence |
| **Capability** | `visual-evidence` — the feature that carries this operation; the licence matrix is on [15 · Editions and licensing](15-Editions-and-Licensing) |
| **MCP tool** | `ragraf_doc_crop` · read-only · idempotent |
| **CLI** | `ragraf -p <config> query doc_crop <locator> [--quote …] [--dpi 110] [--inline]` |

## Why it exists

A `file:line` address is checkable for code and nearly useless for a table,
slide or scan where the value is visible only on the image. The document layer
already addresses `page=`, `sheet=`, `slide=`, `table=`; the crop is looked up
by the bounds recorded by the renderer, not estimated by eye.

## What it solves

- `path:page=N` (PDF) — the page rasterised by PyMuPDF; with `quote` a crop
  around the rectangle found by `search_for` (missing quote or a scan without a
  text layer gives the whole page with a reason).
- `path:sheet=Name[!A1:C5]` (XLSX) — a Pillow layout over the cell values
  records every cell box; the range crop is the union of the recorded bounds
  (not the Excel engine: colours/fonts/formulas are not reproduced — named in
  `limits`).
- `path:slide=N`, `path:slide=N#table=M` (PPTX) — the slide drawn from shape
  geometry; a quote crop covers the matching shapes; a table crop is its box.
- `path:table=N` (DOCX) — a grid over the table rows; Word stores no page
  layout, so paragraphs (`#para=`) are refused with a `doc_get` hint.
- `path:image` — the image pixels (downscaled to 2400 px with reason).

The crop is written to `.ragraf/crops/<sha20>.png` (state dir, outside
`corpus_hash`); the key is deterministic, a repeated call returns the same file
and bytes; `inline=true` adds `data:image/png;base64,...`. `doc_get` hints
`visual_evidence` for croppable addresses.

## Boundaries

- Optional libraries: `pymupdf`, `pillow` (extra `visual`); missing library
  answers `unavailable` with a reason instead of an exception.
- Machine-code refusals: `not_found`, `unsupported_form`, `bad_range`,
  `too_large`, `bad_document`, `bad_locator`.
- Non-Enterprise editions receive `EditionRefusal` from the edition wrapper
  before any rendering.
- New dependencies: optional extra `visual = [pymupdf>=1.24, pillow>=10]`.

## Check

`tests/test_visual_crop.py` (77 properties); document
`docs/03_implementation/VISUAL-EVIDENCE.md`.
