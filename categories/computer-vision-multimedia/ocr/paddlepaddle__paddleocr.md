---
repository: PaddlePaddle/PaddleOCR
url: https://github.com/PaddlePaddle/PaddleOCR
category: computer-vision-multimedia
subcategory: ocr
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, root LICENSE and package/module layout inspected
---

# PaddlePaddle/PaddleOCR

**GitHub:** [https://github.com/PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)  
**Category:** Computer vision and multimedia / OCR and document AI  
**Default branch:** `main`  
**Audit status:** Manual static review of the OCR/document-parsing feature set, Python package metadata, deployment options and license. No OCR model, PDF conversion pipeline or hardware backend was executed.

## Technology stack

- **Language/runtime:** Python 3.9+ in `pyproject.toml`; package is distributed as `paddleocr`.
- **Build/package:** Setuptools with `setuptools_scm`; CLI entry point `paddleocr`.
- **Core ML dependency:** PaddleX OCR core `>=3.8.0,<3.9.0`, plus PyYAML, requests and aiohttp.
- **Optional packages:** Document parsing, information extraction, translation and document-to-Markdown dependency groups are separated as optional extras.
- **Modules/integrations:** Repository contains `paddleocr`, `ppocr`, `ppstructure`, tests, deployment, JavaScript package, MCP server, training and documentation directories.
- **License:** Apache-2.0.

## Core features

- Provides OCR and document-parsing pipelines that convert PDFs and images into structured text/Markdown/JSON, according to the README.
- Includes text detection, recognition, layout analysis, table/document structure and key-information extraction workflows.
- README describes PP-OCRv6 scene/text recognition, PP-StructureV3 structured document conversion and PaddleOCR-VL document visual-language parsing.
- README's 3 December 2026 update announces PaddleOCR-VL-1.8, including additional script support and updated document parsing/layout features.
- Supports CPU/GPU and other hardware routes through PaddlePaddle/PaddleX and provides C++, C#, Java and service deployment paths in its documentation.
- Provides optional acceleration/inference routes including ONNX Runtime, OpenVINO and TensorRT, as documented.

## Why and how it is useful

PaddleOCR is useful for document digitization, searchable PDF ingestion, multilingual text extraction, table/layout processing and OCR-backed RAG/data pipelines. Its distinction from a minimal OCR library is the broader document workflow: detection/recognition can be combined with layout, table and document-structure extraction to create LLM-ready data.

## Evidence and verification status

- [Upstream README](https://github.com/PaddlePaddle/PaddleOCR/blob/main/README.md)
- [Python package metadata](https://github.com/PaddlePaddle/PaddleOCR/blob/main/pyproject.toml)
- [Root LICENSE](https://github.com/PaddlePaddle/PaddleOCR/blob/main/LICENSE)
- [PaddleOCR documentation](https://www.paddleocr.ai/latest/)
- Verified: Python package floor, PaddleX dependency bounds, optional extras, module layout, Apache-2.0 license and README feature descriptions as of 3 December 2026.
- **Model-count/language caveat:** README language/model coverage differs by model family and release. For example, it describes PP-OCRv5 multilingual recognition separately from PP-OCRv6 and PaddleOCR-VL-1.8; do not assume one language-count figure applies to every pipeline.
- **Benchmark caveat:** Accuracy/benchmark and “industry-leading” claims are from the upstream README and linked reports; this audit did not reproduce them.
- **Compatibility caveat:** Match PaddleOCR with the supported PaddleX/PaddlePaddle versions and hardware backend. Optional document parsing/translation extras install additional dependencies; a base install does not imply all capabilities are present.
- Not verified: OCR accuracy on any target language/document set, PDF table fidelity, GPU/NPU compatibility, model download availability, latency or production deployment.
