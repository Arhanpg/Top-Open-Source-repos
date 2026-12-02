---
repository: yzlabai/docparse-rs
url: https://github.com/yzlabai/docparse-rs
category: rag-knowledge-systems
subcategory: document-processing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T4 / E2 / Beta.
---

# yzlabai/docparse-rs

**GitHub:** [https://github.com/yzlabai/docparse-rs](https://github.com/yzlabai/docparse-rs)  
**Category:** rag-knowledge-systems / document-processing  
**Source-report category:** 4. RAG and Knowledge Systems  
**Stars in report (2026-12-02):** 8  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

Converts 12 formats (PDF, DOCX, HTML, XLSX, PPTX, Markdown, CSV, SRT/VTT, LaTeX, EML, PNG/JPEG, AsciiDoc) into byte- deterministic, page+bounding-box-citable JSON, Markdown, RAG chunks, and Google Cloud Open Knowledge Format (OKF v0.1) trees inside a single ~29 MB pure-Rust binary with zero Python, JVM, or C++ runtime dependencies.

## Why it is useful

Tackles deployment bloat and non-determinism in RAG pipelines by interpreting PDF content streams directly for coordinates (author-reported <10 ms warm parse, ~700 pages/s) instead of rasterizing every page to pixels—routing only difficult pages to optional embedded neural models.

## Core features

Scratch-built PDF content-stream interpreter + ToUnicode CMap/AFM font layer; 12 in-process parsers; machine-readable JSON Schema (draft 2020-12) golden-tested against drift; REST OpenAPI (/openapi.json, /schema/{name}) + MCP server; first-class OKF v0.1 directory emitter (-f okf); agent SKILL.md bundle; optional embedded UniRec models for merged-cell tables and formulas→LaTeX.

## Technology stack

Pure Rust 17-crate Cargo workspace (crates/, schemas/, fuzz/, vendor/, skills/), vendored tract patch; zero external runtime deps.

## Architecture

Hexagonal invariant—core crate depends on no PDF library, keeping reading order and serialization format-agnostic; adding a format implements one DocumentParser trait; neural enhancers attach per page via an Enhancer boundary.

## Installation and quick start

Prebuilt macOS/Linux/Windows binaries from GitHub Releases or compile from source via Cargo (honoring vendored tract patch).

## Practical use cases and integration

Fast serverless/edge RAG ingestion, CI- reproducible document pipelines, agentic knowledge-base builds targeting OKF v0.1, and Rust/Go services avoiding Python sidecars.

## Community and trend evidence

Author-reported OmniDocBench (CVPR 2025) benchmark scores (~0.87 text/formula, proxy Overall ≈ 75 vs. Marker 78 and Docling ~80–85); very early adoption (8 stars) requiring independent verification.

## License and security

Apache-2.0; includes dedicated fuzz/ directory for parser fuzzing.

## Limitations and risks

Speed and accuracy benchmarks are author-reported; OCR focuses on zh/en (narrower multilingual OCR than Tesseract/Docling); lags dedicated VLMs on dense academic multi-row tables; no official WASM/Node/Python bindings yet; raw Cargo.toml blob unavailable during browse.

## Engineering value score

8.28 / 10 (Usefulness: 8.8 | Popularity: P4 (C:2.5) | Trend: T4 (A:8.5) — U:8.8 P:8.8 I:9.2 Q:9.0 D:8.8 C:2.5 A:8.5 N:9.4 G:8.8 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo (github.com/yzlabai/docparse-rs). README, 17-crate workspace layout, and benchmark caveats verified; raw Cargo.toml unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
