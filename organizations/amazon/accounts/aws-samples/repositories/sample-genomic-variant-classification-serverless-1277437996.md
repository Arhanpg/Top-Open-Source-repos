# aws-samples/sample-genomic-variant-classification-serverless

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genomic-variant-classification-serverless](https://github.com/aws-samples/sample-genomic-variant-classification-serverless)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genomic-variant-classification-serverless/blob/main/README.md)
- README blob SHA: e1ed9e13b8e293daac9c0f0ba2ca9dbd18e4d092
- README bytes captured: 29800
- README truncated at capture limit: False
- Repository ID: 1277437996
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:00:50+00:00

### Short excerpt (up to 300 words)

> pip install -r lambda/requirements.txt +------------------------------------------------------------------+ +---------------------------+--------------------------------------+ v +------------------------------------------------------------------+ **Python 3.12+** (3.13 recommended **10 of 28 ACMG

### README headings

- Variant Classification API
- Classification tiers
- ACMG criteria engine
- Data sources
- Criteria implemented
- Combining rules (Richards 2015)
- Thresholds and sources
- Important limitations
- Project structure
- Setup
- Prerequisites
- 1. Clone the repository
- 2. Create a virtual environment
- 3. Install dependencies
- Deploy to AWS
- Deploy
- Re-deploy after changes
- If the stack is in ROLLBACK_COMPLETE state
- Stack outputs
- Test the API
- Store your API URL (use the same region you deployed to)
- Health check
- Classify a single variant
- Classify multiple variants
- Fetch raw VEP + gnomAD data
- API endpoints
- POST /classify — request
- POST /classify — response
- POST /classify/batch
- Variant ID format

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 3. Install dependencies

> pip install -r lambda/requirements.txt

### Architecture and design: Architecture

> +------------------------------------------------------------------+ +---------------------------+--------------------------------------+ v +------------------------------------------------------------------+

### Technology and requirements: Prerequisites

> **Python 3.12+** (3.13 recommended

### Limitations and security: Important limitations

> **10 of 28 ACMG

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 73,632 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/requirements.txt (capture: captured) — dependency clues: fastapi, mangum, pydantic, requests, tenacity

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-19T21:27:14Z
- Last pushed: 2026-06-24T17:29:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genomic-variant-classification-serverless)
- [README](https://github.com/aws-samples/sample-genomic-variant-classification-serverless/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genomic-variant-classification-serverless/issues)
- [Releases](https://github.com/aws-samples/sample-genomic-variant-classification-serverless/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
