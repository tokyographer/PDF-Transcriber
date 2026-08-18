# Human Ground Truth

This directory contains human transcription targets for the approved Phase 1 OCR bake-off. Source images are local-only under `storage/phase1/source-pages/` and are not committed.

## Where to Type

Open the matching `.txt` file for each image and replace its `TRANSCRIPTION_PENDING` line with your transcription:

- `pdf_page_009_left.txt` corresponds to `storage/phase1/source-pages/pdf_page_009_left.png`.
- `pdf_page_009_right.txt` corresponds to `storage/phase1/source-pages/pdf_page_009_right.png`.
- Continue the same pattern for PDF pages 010, 048, 125, 136, 139, 143, and 147.

Transcribe the left printed page before the right printed page. Each file represents one printed page, not the complete two-page PDF image.

## Rules

- Work only from the PNG image. Do not copy or consult the PDF text layer, OCR output, search results, or an AI transcription.
- Transcribe all printed text, including running heads, folios, headings, note markers, captions, bibliography, endnotes, and index entries. Phase 1 measures raw OCR; narration filtering is evaluated later.
- Do not transcribe handwriting, underlining, speckles, gutter shadows, or other marks added after printing.
- Preserve spelling, capitalization, punctuation, accents, numerals, and genuine hyphens exactly.
- Join words broken only by printed line wrapping. Keep genuine hyphenated compounds hyphenated.
- Use one blank line between paragraphs or distinct blocks.
- Preserve every semantic line break in verse. Ordinary prose should be one logical line per paragraph, regardless of printed line wrapping.
- For columns, finish the left column before the right column. Do not alternate lines between columns.
- Replace an unreadable character with `�`; never guess. Add the location and concern to `uncertainties.md`.
- Leave `TRANSCRIPTION_PENDING` unchanged until you begin a file. Delete it completely once the transcription is present.

Do not add narration cleanup decisions to these files. They represent visible printed source text in normalized reading order.