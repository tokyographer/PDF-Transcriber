# Phase 0 Gate: Environment and Corpus Inventory

Date: 2026-08-18

No pipeline or evaluation implementation exists at this gate.

## Environment

- Hardware: MacBook Pro (Mac17,2), Apple M5, 10 CPU cores (4 performance and 6 efficiency), 32 GiB unified memory (34,359,738,368 bytes).
- Operating system: macOS 26.5.2, build 25F84.
- Architecture and acceleration constraint: Apple Silicon only. CUDA and cloud inference are forbidden for every stage.
- Installed Python: CPython 3.14.5 at `/opt/homebrew/bin/python3`.
- Installed dependency manager: `uv` 0.11.11 (arm64).
- Installed inspection tools: Poppler `pdfinfo`, `pdftotext`, `pdftoppm`, `pdffonts`, and `pdfimages`.
- Not installed during inspection: Tesseract, MuPDF, and ripgrep.

Python 3.14 is not selected for the project merely because it is installed. The project Python version will be selected at the Phase 1 gate from the versions supported by the OCR/layout candidates and their native wheels. The dependency manager will be `uv`, subject to the same bake-off evidence.

## Workspace

Before this report, the workspace contained only:

- `.github/agents/macos ai developer.agent.md`, a local custom-agent definition with no project architecture or coding conventions beyond its front matter.
- `uploads/`, containing one PDF.

There was no `CLAUDE.md`, README, dependency manifest, test layout, application code, or Git repository. Global workspace conventions therefore control until an architecture is approved.

## Upload Inventory

### LIBRO-LA-INTELIGENCIA-ESPIRITUAL-DE-ZOHAR-Y-MARSCHALL (1).pdf

- SHA-256: `917bd1bbe5c00e572e324365b65b1efaadb46b7329b9741318eca1eb11c3f800`
- File size: 13,970,330 bytes.
- PDF pages: 151. Each PDF page is generally a scan of a two-page book spread; the book reaches printed page 303.
- Source: 300 DPI page images, predominantly 1-bit grayscale CCITT, produced by ABBYY FineReader 8.0 Professional Edition. The cover is RGB JPEG.
- Text layer: present on all 151 PDF pages. It is an old ABBYY OCR layer, not born-digital text. Extraction produced 775,466 bytes. It has coordinates through the PDF text objects but no retained OCR confidence. It must be evaluated rather than trusted or treated as ground truth.
- Scan quality: mostly sharp and high contrast. Material defects include gutter curvature and black gutter bands, light skew/warping, speckle, handwritten underlining and marginal marks, occasional clipped or distorted characters near the gutter, and sparse/illustrated pages. Existing OCR shows character substitutions, split words, incorrect accents, and severe interleaving in multi-column/back-matter pages.
- Languages observed by inspection: Spanish is the narrative language. English occurs in titles and bibliographic citations. Latin bibliographic abbreviations and transliterated names/terms also occur. No non-Latin script was confirmed by visual inspection.
- Layout: mixed. Normal printed pages are one column, but each PDF image contains left and right printed pages and therefore requires spread splitting. The thematic index uses two columns per printed page, producing four reading lanes in one PDF image. The table of contents and numbered notes add other structured layouts.
- Hard features observed: changing running heads, folios, chapter/part openings, superscript note references, endnotes, bibliography, thematic index, verse, centered quotations/epigraph-like passages, block quotations, illustrations and captions, italics/emphasis, genuine hyphenation, line-end word breaks, cross-spread/page continuation, roman numerals, abbreviations, ellipses, diacritics, and handwritten marks that must not enter narration.

## Hard-Case Coverage

The sole PDF covers these required cases:

- Verse whose line breaks must survive: confirmed, especially PDF page 125 (printed page 251).
- Block quotations and epigraph-like centered passages: confirmed.
- Running heads that reuse section/chapter wording: confirmed in the body; the exact "same title once, suppress all running copies" behavior still needs a hand-labelled fixture.
- Cross-page paragraph continuation and likely cross-page word breaks: confirmed by inspection of consecutive spreads; exact cases must be hand-labelled rather than inferred from the faulty OCR layer.
- Genuine hyphenated compounds mixed with line-end hyphens: confirmed.
- Superscript inline note markers: confirmed.
- Numerals, roman numerals, abbreviations, ellipses, italics, Spanish diacritics, and mixed Spanish/English passages: confirmed.
- Bibliography, endnotes, and index back matter: confirmed at PDF pages 139-151.

The corpus does not currently confirm or adequately represent:

- A decorative drop cap combined with small caps at a chapter opening.
- A true bottom-of-page footnote. This book uses superscript references with endnotes; endnote pages are not equivalent to footnotes for layout testing.
- A conventional single-page scan. Every substantive source image is a two-page spread.
- Non-Latin script.
- A clearly degraded low-resolution or low-contrast prose page. The present defects are mostly gutter distortion, marks, and OCR/layout errors.
- A verified table. Structured lists, questionnaires, illustrations, captions, bibliography, notes, and index pages exist, but no true table was confirmed.
- A second book or a second typeface/scanning workflow, so repeated-element and classifier generalization cannot be measured across books.

These gaps prevent claiming full section 5 coverage from the current corpus.

## Proposed Worked Examples

These pages are proposed for user-confirmed examples; no text has been declared as ground truth.

1. PDF page 125, especially printed page 251: body prose, a centered multi-line poem, running head, folio, and an illustrated/captioned facing page. Expected behavior is to preserve every poetic line break, remove running furniture, keep body paragraph boundaries, and handle the illustration caption according to settings.
2. PDF page 147, printed pages 294-295: a two-page spread where each printed index page has two columns. Expected behavior is four-lane reading order with no cross-column interleaving; the whole index is omitted from narration by default.
3. PDF page 143, printed pages 286-287: numbered endnotes with italics, abbreviations, headings, folios, and two printed pages in one image. This is useful for note-section classification and configurable removal, but it is explicitly not a bottom-of-page footnote example.

## Proposed Evaluation Fixture Set

For the Phase 3 hand transcription, the initial proposal is eight complete PDF pages (sixteen printed-page sides where both sides contain material):

- PDF page 9: chapter opening and superscript note marker.
- PDF page 10: ordinary body prose, alternating running heads, folios, gutter distortion, underlining, and marginal marks.
- PDF page 48: ordinary prose plus a centered/block quotation.
- PDF page 125: verse, captions, and illustrations.
- PDF page 136: appendix opening and numbered structured content.
- PDF page 139: bibliography and mixed-language citations.
- PDF page 143: endnotes.
- PDF page 147: true multi-column index.

This is a proposal only. The user must confirm the page set before manually transcribing it. No OCR engine or model output may be used as ground truth.

## Reversible Decisions Made Unilaterally

- Phase 0 artifacts are documentation and repository hygiene only; no pipeline code is permitted before later gates.
- The source hash is the document identity; the uploaded filename is not an identity key.
- PDF page numbers and printed page numbers are reported separately because one PDF page is usually a two-page spread.
- Existing ABBYY text is treated as an OCR candidate in the Phase 1 bake-off, not as trusted source text or ground truth.
- Emphasis is omitted from plain narration text as markup but preserved as span metadata in the JSON sidecar, enabling optional SSML projection later without changing words.
- Generated caches, model weights, outputs, local settings, and uploads will be excluded from version control.
- No model, OCR engine, layout engine, Python minor version, web stack, thresholds, or performance budgets have been selected before the Phase 1 evidence exists.

## Specification Tensions Requiring Resolution

- "The author's text and nothing else" can conflict with settings that preserve captions, footnotes, references, bibliography, or index material, because some of that text may be editorial or third-party material. The canonical model can preserve all source text while narration filtering applies a user-approved inclusion policy, but the default and meaning of "author's text" must be explicit.
- A literal insertion rate defined as characters present in output but absent from raw OCR cannot remain zero when an allowed de-ligature or confusion-table repair introduces the correct character that OCR missed. The metric should report at least two values: unexplained insertions (target zero) and explained insertions attributable to logged, allowed operations. This interpretation requires approval.

## Approval Questions

1. Can you supply representative material for the missing hard cases: drop-cap plus small-caps opening, a bottom-of-page footnote, a conventional single-page scan, a degraded page, and a true table? Non-Latin material is only needed if you expect the product to support it. A second scanned book would also make repeated-element/generalization testing meaningful.
2. Please confirm the observed lexicon languages before any lexicon-dependent implementation: Spanish primary, English secondary, with Latin abbreviations and transliterated names preserved verbatim. Is any additional language expected?
3. Do you approve the three proposed worked-example pages (PDF 125, 147, and 143), acknowledging that page 143 tests endnotes rather than footnotes?
4. Do you approve the proposed eight-PDF-page ground-truth fixture set, or would you like pages added or replaced before hand transcription?
5. Do you approve preserving emphasis only in sidecar span metadata while emitting plain words in `.txt` by default?
6. May Phase 1 install local-only benchmark dependencies and download model weights solely for offline bake-off use? No document data, page image, or extracted text will be sent off the machine.
7. For narration filtering, does "author's text" include author-written footnotes and captions when their settings are enabled, while editorial references, bibliography, index, and publisher material remain excluded by default?
8. Do you approve splitting insertion rate into unexplained insertions (target zero) and explained insertions from logged allow-listed transformations, while also reporting the raw total?

## Gate Responses

Responses received 2026-08-18:

1. Additional representative material cannot be supplied. The missing hard cases remain unverified limitations; they must not be represented as corpus-tested.
2. Supported lexicon priority is English primary and Spanish secondary. This is a product requirement distinct from the observed corpus, which is primarily Spanish.
3. The three proposed worked examples are approved.
4. Approved with the overall Phase 0 approval: use PDF pages 9, 10, 48, 125, 136, 139, 143, and 147 for the proposed ground-truth fixture set.
5. Approved: emphasis is preserved in sidecar span metadata while `.txt` remains plain text by default.
6. Approved: Phase 1 may install local-only benchmark dependencies and download model weights for offline use. Document data must remain local.
7. Approved: enabled author-written footnotes and captions count as author's text; editorial references, bibliography, index, and publisher material are excluded by default.
8. Approved: report raw, explained, and unexplained insertion rates, with unexplained insertions targeting zero.

## Gate Decision

Phase 0 was approved by the user on 2026-08-18. Phase 1 may begin, but no ground-truth transcription or pipeline implementation is authorized before its respective later gate.