# aws-samples/sample-secrets-manager-audit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-secrets-manager-audit](https://github.com/aws-samples/sample-secrets-manager-audit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-secrets-manager-audit/blob/main/README.md)
- README blob SHA: 8762f451d4669264afae37ecc369d085aac9a923
- README bytes captured: 31651
- README truncated at capture limit: False
- Repository ID: 1222993533
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:02:48+00:00

### Short excerpt (up to 300 words)

> secrets-audit --secret <your-secret-name-or-arn> --output git clone git@ssh.gitlab.aws.dev:rayelkin/secrets-audit.git cd ┌─────────────────────────────────────────────────────────┐ │ Workload Account Python 3.11 or later

### README headings

- secrets-audit
- The Problem
- Quick Start
- What It Does
- Architecture
- Prerequisites
- Installation
- From source
- For development (includes test dependencies)
- Dependencies
- Usage
- Basic (single account, table output)
- Targeting a specific region
- Audit a secret by name in us-west-2 (no need for the full ARN)
- With Identity Center resolution
- Option A: Named AWS CLI profile (recommended if you have one configured)
- Option B: Explicit account ID and role ARN
- Including last-accessed timestamps from CloudTrail
- Include last-accessed timestamps from CloudTrail (slower on high-volume accounts)
- Suppressing progress messages
- Suppress progress messages for scripted/automated use
- Including secret version metadata
- Include version IDs, staging labels, and creation dates in the report
- Output formats
- JSON (machine-readable, full detail)
- CSV (spreadsheet-friendly, includes IC group member rows)
- PDF (formatted for print/audit submission)
- Write to file instead of stdout
- Using a secret ARN instead of name
- CLI reference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> secrets-audit --secret <your-secret-name-or-arn> --output

### Getting started and usage: Quick Start

> git clone git@ssh.gitlab.aws.dev:rayelkin/secrets-audit.git cd

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────┐ │ Workload Account

### Technology and requirements: Prerequisites

> Python 3.11 or later

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 187,206 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, click, hypothesis, moto, pytest, pytest-cov, reportlab, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-02T18:41:00Z
- Last pushed: 2026-08-02T18:40:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-secrets-manager-audit)
- [README](https://github.com/aws-samples/sample-secrets-manager-audit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-secrets-manager-audit/issues)
- [Releases](https://github.com/aws-samples/sample-secrets-manager-audit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
