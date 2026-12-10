# aws-samples/sample-parquet-file-inspector

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-parquet-file-inspector](https://github.com/aws-samples/sample-parquet-file-inspector)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-parquet-file-inspector/blob/main/README.md)
- README blob SHA: 0f2563062075a484c60bb3ea38878c66b4c2236f
- README bytes captured: 11690
- README truncated at capture limit: False
- Repository ID: 1416743641
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:01:25+00:00

### Short excerpt (up to 300 words)

> **Structure Explorer** - Navigate User's Browser ├── index.html Node.js >= 18 AWS S3 bucket is **fully

### README headings

- Parquet File Inspector
- Features
- Screenshots
- Structure tab - schema
- Structure tab - row group and column chunks
- Structure tab - column statistics
- Table view
- SQL query console
- Architecture
- Prerequisites
- Quick Start
- Deploy Locally
- 1. Download the DuckDB-WASM binaries (~73MB, into src/frontend/duckdb/)
- 2. Generate the demo dataset (writes to sample-data/iot_sensors.parquet)
- 3. For LOCAL serving only, copy the demo file next to index.html
- (local serving serves everything from src/frontend/)
- 4. Serve
- open http://localhost:8080
- Deploy to AWS
- Install dependencies
- One time per account+region:
- (find account: aws sts get-caller-identity --query Account --output text)
- Then:
- Output: CloudFront URL
- Sample Data
- Synthetic IoT sensor readings - 500K rows, 4-5 row groups, ~18MB.
- Writes to sample-data/. This is the file the "Load Demo" button loads,
- so copy it to src/frontend/ when serving locally.
- Project Structure
- How It Works

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Structure Explorer** - Navigate

### Architecture and design: Architecture

> User's Browser ├── index.html

### Technology and requirements: Prerequisites

> Node.js >= 18 AWS

### Limitations and security: Security

> S3 bucket is **fully

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HTML | 35,917 |
| JavaScript | 35,005 |
| Python | 5,050 |
| Shell | 4,027 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/package.json (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-12-03T19:50:06Z
- Last pushed: 2026-10-14T12:35:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-parquet-file-inspector)
- [README](https://github.com/aws-samples/sample-parquet-file-inspector/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-parquet-file-inspector/issues)
- [Releases](https://github.com/aws-samples/sample-parquet-file-inspector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
