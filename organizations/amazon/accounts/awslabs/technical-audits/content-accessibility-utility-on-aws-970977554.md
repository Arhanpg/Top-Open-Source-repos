# awslabs/content-accessibility-utility-on-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/content-accessibility-utility-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:01:46+00:00

## Project purpose

Copyright 2025 Amazon.com, Inc. or its affiliates. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

A comprehensive solution for converting PDF documents to accessible HTML and remediating accessibility issues in web content

## Core features

- Convert PDF documents to accessible HTML, preserving layout and visual appearance: Convert PDF documents to accessible HTML, preserving layout and visual appearance
  - Evidence: README.md#Features
- Extract and embed images: Extract and embed images
  - Evidence: README.md#Features
- Audit HTML for WCAG 2.1 and 2.2 accessibility compliance: Audit HTML for WCAG 2.1 and 2.2 accessibility compliance
  - Evidence: README.md#Features
- Remediate common accessibility issues using Amazon Bedrock models, including: Remediate common accessibility issues using Amazon Bedrock models, including
  - Evidence: README.md#Features
- Optional **browser-backed (rendered) audit** that detects computed-style and: Optional **browser-backed (rendered) audit** that detects computed-style and
  - Evidence: README.md#Features
- Optional **accessibility agent** (Strands) that: Optional **accessibility agent** (Strands) that
  - Evidence: README.md#Features
- Optional **internationalization ([i18n])** that translates worked-on content: Optional **internationalization ([i18n])** that translates worked-on content
  - Evidence: README.md#Features
- Single-page and multi-page output formats: Single-page and multi-page output formats
  - Evidence: README.md#Features
- Batch processing for large-scale document processing: Batch processing for large-scale document processing
  - Evidence: README.md#Features
- Detailed usage tracking for BDA pages and Bedrock tokens, plus cost analysis: Detailed usage tracking for BDA pages and Bedrock tokens, plus cost analysis
  - Evidence: README.md#Features
- Streamlit sample web interface with usage visualization: Streamlit sample web interface with usage visualization
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Pillow, PyYaml, beautifulsoup4, bedrock-agentcore, boto3, botocore, bs4, content-accessibility-utility-on-aws, defusedcsv, nh3, pydantic, pypdf
- Build/package tools: Bundler manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: content_accessibility_utility_on_aws/cli.py, webapp/app.py, .github/scripts/extract-release-notes.sh, .github/scripts/test-extract-release-notes.sh

## Setup and usage

- Quickstart: The audit path needs only a pip install and an HTML file — no AWS account
- Quickstart: pip install content-accessibility-utility-on-aws
- Quickstart: content-accessibility-utility-on-aws audit -i page.html -o report.html -f html
- Quickstart: Open report.html for a human-readable accessibility report. For the full
- Quickstart: convert → audit → remediate workflow on a PDF (which uses Amazon Bedrock), see

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/content-accessibility-utility-on-aws/blob/main/README.md
- README SHA: f8be505510c65703b11e8c9c27d2b5c9b9758e29
- Manifests: pyproject.toml, requirements.txt, deployment/requirements.txt, docs/Gemfile, content_accessibility_utility_on_aws/deployment_assets/requirements.txt
- Sampled source files: content_accessibility_utility_on_aws/cli.py, webapp/app.py, .github/scripts/extract-release-notes.sh, .github/scripts/test-extract-release-notes.sh
- Git tree state: captured
- Evidence fingerprint: 648f24cf15483ffb5aed83d1690911c807c6e5dba85393d6dd823a50517652ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
