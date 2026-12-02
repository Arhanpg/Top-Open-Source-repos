---
repository: docling-project/docling
url: https://github.com/docling-project/docling
category: rag-knowledge-systems
subcategory: document-processing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# docling-project/docling

**GitHub:** [https://github.com/docling-project/docling](https://github.com/docling-project/docling)  
**Category:** rag-knowledge-systems / document-processing  
**Source-report category:** 4. RAG and Knowledge Systems  
**Stars in report (2026-12-02):** 71,300  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Parses complex unstructured enterprise documents— PDFs, Office suites, Apple iWork, audio, emails, patents, and XBRL financial filings—into a unified lossless DoclingDocument representation with exact reading order, tables, formulas, and charts for RAG.

## Why it is useful

Directly addresses one of the primary failure modes in production RAG (lossy PDF layout and table extraction) while supporting fully local air-gapped execution and native VLM (GraniteDocling) + MCP server workflows.

## Core features

Unified DoclingDocument model; Markdown/HTML/DocLang/DocTags/lossless JSON exports; HybridChunker preserving table headers and section hierarchy; extensive OCR backends (easyocr, rapidocr, tesserocr, ocrmac, onnxruntime); chart-to-table extraction; ASR audio support; docling- serve API; native LangChain/LlamaIndex/CrewAI/Haystack/Qdrant integrations.

## Technology stack

Python >=3.10,<4.0 (Python 3.9 dropped in v2.70.0), PyPI extras (asr, audio, rapidocr, vlm, xbrl, remote-serving), docling-core (10 direct / 18 indirect dependencies verified on deps.dev with PyPI Publish Attestation).

## Architecture

Pluggable DocumentConverter pipeline separating format ingestion, layout/table/formula AI models, unified document IR, and chunking/serialization; companion docling-graph converts documents to NetworkX/Cypher knowledge graphs.

## Installation and quick start

pip install docling; CLI docling https://arxiv.org/pdf/2206.01062 or VLM mode docling --vlm-model granite_docling ...; Python DocumentConverter().convert(source).document.export_to_markdown().

## Practical use cases and integration

Production RAG ingestion into Qdrant or PostgreSQL/pgvector, financial XBRL/patent extraction, air-gapped enterprise compliance parsing, and MCP document tools for agents.

## Community and trend evidence

71.3k stars, PyPI Production/Stable classifier with verified GitHub Actions publish attestation (Nov 30, 2026), active r/Rag and dev.to evaluations.

## License and security

MIT License (SPDX verified on PyPI); docling-core dependency tree predominantly MIT/Apache/BSD with 3 non-standard transitive entries flagged by deps.dev; supports offline/air-gapped deployments.

## Limitations and risks

Heavy Python ML dependency stack vs. single-binary Rust parsers; PaddleOCR was deliberately avoided in favor of RapidOCR (issue #541); raw pyproject.toml blob unavailable on GitHub web page (verified via PyPI + deps.dev instead).

## Engineering value score

9.37 / 10 (Usefulness: 9.6 | Popularity: P1 (C:9.6) | Trend: T1 (A:9.8) — U:9.6 P:9.6 I:9.0 Q:9.2 D:9.3 C:9.6 A:9.8 N:8.8 G:9.6 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo, PyPI metadata (2.155.0), and deps.dev docling-core graph (github.com/docling-project/docling, pypi.org/project/docling/, deps.dev). README, PyPI extras, and dependency provenance verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
