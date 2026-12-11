# aws-samples/sample-synthetic-document-generator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-synthetic-document-generator](https://github.com/aws-samples/sample-synthetic-document-generator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-synthetic-document-generator/blob/main/README.md)
- README blob SHA: 4a654f6d85363c7001ff3d84ee416b88c09b8e89
- README bytes captured: 25785
- README truncated at capture limit: False
- Repository ID: 1250682644
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:43:46+00:00

### Short excerpt (up to 300 words)

> pocsynth schema --from-prompt "a Given an input PDF There are two ways **Python 3.10+** **uv** on This tool is a

### README headings

- PoC Accelerator Synthetic Document Generator
- What it does
- Typical use cases
- Multiple variants from one input
- 3 independent synthetic variants
- → contract_1/contract_cleaned.html
- → contract_2/contract_cleaned.html
- → contract_3/contract_cleaned.html
- Structured data pipeline
- One-shot — the whole pipeline in a single command (safe-by-default):
- Or drive the stages by hand —
- Fastest path — a bundled preset, zero AWS, instant:
- From a natural-language description (one small paid call):
- From a reference document (the cost-saver):
- Demo UI
- Quick example
- 1. Grab the sample PDF
- 2. Verify AWS wiring (6s, one real call each to STS / Bedrock / Comprehend)
- 3. Pre-flight cost estimate (offline, ±30-50%)
- → ~$0.40 total (Bedrock ~$0.31 + Comprehend ~$0.09)
- 4. Convert with defaults: Sonnet 4.6, HTML, synthetic, PII audit, redacted CSV
- Prerequisites
- Install & use
- Option 1: CLI
- Install
- Example: convert a PDF, synthetic HTML, with PII audit
- Example: agent-driven (`--json` contract)
- Example: estimate cost before running
- → total_cost_usd ~0.40 for 25 pages, ±30-50%
- Example: PII audit an existing HTML/MD/TXT file

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: From a natural-language description (one small paid call):

> pocsynth schema --from-prompt "a

### Features and capabilities: What it does

> Given an input PDF

### Getting started and usage: Install & use

> There are two ways

### Technology and requirements: Prerequisites

> **Python 3.10+** **uv** on

### Limitations and security: Security and data handling

> This tool is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 908,533 |
| Shell | 4,112 |
| PowerShell | 1,789 |
| HTML | 293 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: beautifulsoup4, boto3, charset-normalizer, faker, fastapi, html2text, pymupdf, python-multipart, requests, rich, typer, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 37
- Forks at capture: 0
- Last updated: 2026-11-30T18:23:05Z
- Last pushed: 2026-10-06T03:26:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-synthetic-document-generator)
- [README](https://github.com/aws-samples/sample-synthetic-document-generator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-synthetic-document-generator/issues)
- [Releases](https://github.com/aws-samples/sample-synthetic-document-generator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
