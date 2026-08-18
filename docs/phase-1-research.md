# Phase 1: Technology Research and Bake-Off

Research date: 2026-08-18

Status: in progress; awaiting human ground truth before accuracy benchmarking.

## Local Preparation

- CPython 3.12.13 was installed through `uv` for isolated benchmark environments.
- Tesseract 5.5.2 with Leptonica 1.87.0 was installed through Homebrew.
- English (`eng`) and Spanish (`spa`) trained data are available.
- Eight approved PDF spreads were rendered at 300 DPI into sixteen printed-page images under ignored `storage/phase1/source-pages/`.
- A Tesseract TSV smoke test on PDF page 125 right produced word boxes and confidence fields. This verifies the installation only; it is not an accuracy benchmark.
- Human transcript templates and their TOML manifest are under `benchmarks/ground_truth/`.

## Runtime Choice

The provisional bake-off runtime is CPython 3.12 managed by `uv`. Python 3.12 has native Apple Silicon support across the current PaddlePaddle, PaddleOCR, PyObjC Vision, MLX, and MLX-VLM candidates. The installed Python 3.14 is not selected because current PaddlePaddle and MLX-VLM compatibility does not cover the complete candidate set.

This choice applies to Phase 1 benchmarking only. The production Python version is selected at the Phase 1 gate from measured compatibility and the winning stack.

## Candidate Matrix

| Candidate | Confidence | Geometry | Apple Silicon path | License | Bake-off role |
| --- | --- | --- | --- | --- | --- |
| macOS Vision `VNRecognizeTextRequest` | Candidate/string confidence | Observation and substring boxes | Native on-device Vision | Apple SDK terms; PyObjC MIT | Primary native OCR candidate |
| Tesseract 5 | Word confidence | TSV, hOCR, ALTO, PAGE boxes | Native arm64 CPU | Apache-2.0 | Transparent deterministic baseline |
| PaddleOCR PP-OCRv6 | Detection and recognition scores | Polygons, line boxes, optional character coordinates | Native arm64 CPU wheel | Apache-2.0 | Primary portable OCR candidate |
| Existing ABBYY layer | No retained confidence | PDF text coordinates | Already embedded | Existing source artifact | Legacy baseline only |
| PaddleOCR-VL-1.6 through MLX-VLM | No calibrated OCR confidence | Generated regions/structure | MLX Metal | Apache-2.0 | Structure labels or explicit edit proposals only |
| dots.ocr 4-bit through MLX-VLM | No calibrated OCR confidence | Generated category and box data | MLX Metal | MIT | Layout-only experimental candidate |

Full-page VLM transcription is disqualified as canonical OCR because it regenerates running prose and cannot satisfy the fidelity policy. VLM output may be evaluated only as labels on existing regions or explicit edit proposals against identified OCR spans.

## Planned Configurations

- Vision: accurate recognition, language correction on/off, English/Spanish ordering.
- Tesseract: `eng+spa`, OEM 1, PSM 3/4/6, `tessdata_fast` and `tessdata_best`.
- PaddleOCR: PP-OCRv6 medium and small, with preprocessing stages measured separately.
- ABBYY: current PDF text layer, including known reading-order failures.
- VLM layout: deterministic decoding, schema-constrained labels/boxes, repeated-run disagreement, and explicit detection of forbidden prose emission.

Every approved PDF spread is evaluated as separate left and right printed pages. PDF page 147 additionally tests multi-column reading order within each printed page.

## Required Measurements

- CER and WER by page and difficulty after human ground truth is complete.
- Confidence availability and observed calibration.
- Bounding-box completeness and reading-order failures.
- Pages per minute, peak resident memory, and model size on disk.
- License and local-only operation.
- Insertions and fluent unsupported text on degraded regions.

No benchmark result will be reported until it has been measured on the target Mac.

## Sources

Accessed 2026-08-18:

- Apple Vision, Recognizing text in images: https://developer.apple.com/documentation/vision/recognizing-text-in-images
- Apple Vision, `VNRecognizeTextRequest`: https://developer.apple.com/documentation/vision/vnrecognizetextrequest
- PyObjC Vision package: https://pypi.org/project/pyobjc-framework-Vision/
- Tesseract repository and documentation: https://github.com/tesseract-ocr/tesseract
- Tesseract API examples: https://tesseract-ocr.github.io/tessdoc/APIExample.html
- Homebrew Tesseract formula: https://formulae.brew.sh/formula/tesseract
- PaddleOCR installation: https://www.paddleocr.ai/latest/en/version3.x/installation.html
- PP-OCRv6 documentation: https://www.paddleocr.ai/latest/en/version3.x/algorithm/PP-OCRv6/PP-OCRv6.html
- PaddleOCR-VL Apple Silicon guide: https://www.paddleocr.ai/latest/en/version3.x/pipeline_usage/PaddleOCR-VL-Apple-Silicon.html
- PaddleOCR-VL-1.6 model card: https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6
- MLX-VLM repository: https://github.com/Blaizzy/mlx-vlm
- dots.ocr model card: https://huggingface.co/dots-studio/dots.ocr
- dots.ocr MLX 4-bit conversion: https://huggingface.co/mlx-community/dots.ocr-4bit