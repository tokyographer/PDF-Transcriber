# PDF Transcriber

## Purpose

Convert scanned books into narration-ready plain text while preserving the author's words exactly. Fidelity takes priority over narration cleanup whenever they conflict.

## Architecture

No architecture is approved yet. See `docs/phase-0-gate.md`; Phase 2 will define module boundaries and the canonical SQLite document model.

## Run Order

No application commands exist at Phase 0.

## Hardware & Environment

- Verified target: MacBook Pro Mac17,2, Apple M5, 10 CPU cores, 32 GiB unified memory.
- Verified OS: macOS 26.5.2 (25F84).
- No CUDA and no cloud inference.
- Python version will be selected from Phase 1 compatibility and benchmark evidence.
- Dependency manager: `uv`, pending confirmation with the selected stack.

## Key Dependencies & Gotchas

- Source PDF pages may contain two scanned book pages and must not be treated as one ordinary text page.
- The existing ABBYY OCR layer has no retained confidence and is not ground truth.
- A model may label existing blocks or propose explicit span edits; it must never regenerate page prose.

## Configuration

No runtime configuration is defined at Phase 0.

## Never Do

- Never use CUDA or cloud inference.
- Never send source images or text to a remote service.
- Never summarize, paraphrase, translate, modernize, reorder, invent, or silently correct source prose.
- Never allow a model to emit replacement running text.
- Never use OCR or model output as evaluation ground truth.
- Never commit uploads, generated output, caches, model weights, `.env`, or `config.toml`.
- Never log document text, filenames, personal data, or secrets.
- Never degrade silently on a fidelity-relevant error.

## Current Status

Phase 0 was approved on 2026-08-18. Phase 1 technology research is in progress; accuracy benchmarking awaits human transcription under `benchmarks/ground_truth/`. No pipeline or evaluation code exists.

## Future Integration

The CLI core must remain independently usable. A localhost-only review UI will be built after core and evaluation gates pass.