# aws-samples/sample-textract-field-memory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-textract-field-memory](https://github.com/aws-samples/sample-textract-field-memory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-textract-field-memory/blob/main/README.md)
- README blob SHA: 6e20aec71692635148fa121c7311b03d41892dad
- README bytes captured: 38212
- README truncated at capture limit: False
- Repository ID: 1281894695
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Spatial field location memory for document processing pipelines. Learns field positions, validates extractions, identifies document types by layout, detects drift, and monitors template health. Zero dependencies, pure Python.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:57:46+00:00

### Short excerpt (up to 300 words)

> data = memory.export_template("employment-form", fmt="json") Does not call AWS pip install textract-field-memory graph LR subgraph Input

### README headings

- textract-field-memory
- Disclaimer
- The Problem
- Beyond Document Processing
- Try It in 30 Seconds
- Should You Use This?
- Architecture
- FAQ
- Installation
- Quick Start
- 1. Train — feed documents after OCR extraction
- 2. Use — spatial lookup, identification, validation
- → [FieldMatch(combined_score=0.95, spatial_score=0.93, within_expected_region=True)]
- → TemplateMatch(template_id="employment-form", similarity_score=0.87)
- 3. Monitor — health, drift, stability
- → TemplateHealthReport(overall_health_grade="excellent", mean_confidence=0.94)
- → DriftReport(is_drifting=False, overall_drift_score=0.02)
- → {"Employee Name": 0.97, "SSN": 0.95, "Address": 0.82}
- 4. Operate — batch, export, system dashboard
- → BatchResult(success_count=48, failure_count=2, total_count=50)
- → SystemSummary(total_templates=5, total_documents=1200, health="excellent")
- What It Does
- When to Use It
- Why No LLM Inside?
- Configuration
- Config File
- Scoring weights
- Identification thresholds
- Drift detection
- Spatial tolerance

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: → SystemSummary(total_templates=5, total_documents=1200, health="excellent")

> data = memory.export_template("employment-form", fmt="json")

### Features and capabilities: What It Does NOT Do

> Does not call AWS

### Getting started and usage: Installation

> pip install textract-field-memory

### Architecture and design: Architecture

> graph LR subgraph Input

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 305,016 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: hypothesis, plotly, pytest, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 25
- Forks at capture: 6
- Last updated: 2026-11-12T04:47:01Z
- Last pushed: 2026-11-12T03:46:59Z
- Topics: anomaly-detection, aws, document-processing, field-extraction, idp, ocr, spatial-memory, template-learning, textract

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-textract-field-memory)
- [README](https://github.com/aws-samples/sample-textract-field-memory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-textract-field-memory/issues)
- [Releases](https://github.com/aws-samples/sample-textract-field-memory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
