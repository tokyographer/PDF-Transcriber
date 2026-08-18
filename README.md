# PDF Transcriber

PDF Transcriber is planned as a local-only Python CLI and review UI for converting scanned books into narration-ready text with token-level provenance. Phase 0 is approved and the project is ready for Phase 1 technology research and benchmarking; no processing pipeline has been implemented.

## Current Status

See [docs/phase-0-gate.md](docs/phase-0-gate.md) for the verified machine environment, source inventory, corpus coverage gaps, proposed fixtures, and approval questions.

Phase 1 research is recorded in [docs/phase-1-research.md](docs/phase-1-research.md).

## Human Transcription

Transcribe the approved fixture images using the files in [benchmarks/ground_truth](benchmarks/ground_truth/README.md). The page images are local-only under `storage/phase1/source-pages/`; each `_left.png` or `_right.png` image has a matching `.txt` file.

Replace `TRANSCRIPTION_PENDING` in each `.txt` file with the visible printed text. Follow the ground-truth README exactly and record uncertain characters in `benchmarks/ground_truth/uncertainties.md` rather than guessing.

## Privacy

Source documents, generated text, caches, model weights, and local configuration are excluded from version control. The finished system must not use cloud inference or send document content off the machine.

## Usage

There are no application run commands until the technology and architecture gates are approved.