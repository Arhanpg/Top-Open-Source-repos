# microsoft/markitdown

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/markitdown](https://github.com/microsoft/markitdown)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/markitdown/blob/main/README.md)
- README blob SHA: 8395168cb81caaf198c7c78a63b46447168287d2
- README bytes captured: 21575
- README truncated at capture limit: False
- Repository ID: 888092115
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Python tool for converting files and office documents to Markdown.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:28:00+00:00

### Short excerpt (up to 300 words)

> If you are using MarkItDown requires Python 3.10 MarkItDown performs I/O with

### README headings

- MarkItDown
- Why Markdown?
- Prerequisites
- NOTE: Be sure to use 'uv pip install' rather than just 'pip install' to install packages in this virtual environment
- Installation
- Usage
- Command-Line
- Optional Dependencies
- Plugins
- markitdown-ocr Plugin
- Azure Content Understanding
- When to use Content Understanding
- Zero-config — auto-selects analyzer per file type
- Output includes YAML front matter with extracted fields:
- ---
- contentType: document
- fields:
- VendorName: CONTOSO LTD.
- InvoiceDate: '2019-11-15'
- ---
- <!-- page 1 -->
- ...
- Azure Document Intelligence
- Python API
- Docker
- Contributing
- What to Contribute
- In scope
- Out of scope
- Extending MarkItDown Without Changing This Repository

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: NOTE: Be sure to use 'uv pip install' rather than just 'pip install' to install packages in this virtual environment

> If you are using

### Technology and requirements: Prerequisites

> MarkItDown requires Python 3.10

### Limitations and security: Security Considerations

> MarkItDown performs I/O with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 947,717 |
| Dockerfile | 1,267 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- packages/markitdown-mcp/Dockerfile (capture: captured)
- packages/markitdown-mcp/pyproject.toml (capture: captured) — dependency clues: markitdown, mcp
- packages/markitdown-ocr/pyproject.toml (capture: captured) — dependency clues: Pillow, PyMuPDF, defusedxml, mammoth, markitdown, openai, openpyxl, pandas, pdfminer.six, pdfplumber, python-docx, python-pptx
- packages/markitdown-sample-plugin/pyproject.toml (capture: captured) — dependency clues: markitdown, striprtf
- packages/markitdown/pyproject.toml (capture: captured) — dependency clues: SpeechRecognition, azure-ai-contentunderstanding, azure-ai-documentintelligence, azure-identity, beautifulsoup4, certifi, charset-normalizer, defusedxml, lxml, magika, mammoth, markdownify, olefile, openpyxl, pandas, pdfminer.six, pdfplumber, pydub, python-pptx, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 198912
- Forks at capture: 15123
- Last updated: 2026-11-29T08:53:22Z
- Last pushed: 2026-11-07T00:14:01Z
- Topics: autogen, autogen-extension, langchain, markdown, microsoft-office, openai, pdf

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/markitdown)
- [README](https://github.com/microsoft/markitdown/blob/main/README.md)
- [Issues](https://github.com/microsoft/markitdown/issues)
- [Releases](https://github.com/microsoft/markitdown/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
