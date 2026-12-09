# aws-samples/sample-metric-archivist-timeshift

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-metric-archivist-timeshift](https://github.com/aws-samples/sample-metric-archivist-timeshift)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-metric-archivist-timeshift/blob/main/README.md)
- README blob SHA: a4292af589993f42ad1946ff8aca6ba4b26c9eaa
- README bytes captured: 10044
- README truncated at capture limit: False
- Repository ID: 1150050576
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:30:51+00:00

### Short excerpt (up to 300 words)

> CloudWatch metric storage can The application consists of AWS CLI configured with S3 bucket has encryption

### README headings

- Metric Archivist
- This is a sample!
- Overview
- Architecture
- Data Flow
- Features
- Metric Migration
- Time-Shifted Data Visualization
- Prerequisites
- Deployment
- Step 1: Set up S3 CSV Data Source (Required for Time-Shifting)
- Step 2: Build and Deploy
- Build the application
- Deploy with guided prompts
- Step 3: Note the Outputs
- Usage
- Triggering a Metric Migration
- Request Parameters
- Response
- Using Time-Shifted Metrics in CloudWatch
- ISO 8601 Duration Examples
- Testing
- Load Testing with k6
- Install k6 (if not already installed)
- macOS: brew install k6
- Other: https://k6.io/docs/getting-started/installation/
- Run the load test
- Manual Testing
- Get the API endpoint from stack outputs
- Send a test request

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> CloudWatch metric storage can

### Architecture and design: Architecture

> The application consists of

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> S3 bucket has encryption

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 38,896 |
| JavaScript | 4,093 |
| Shell | 4,003 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sam/metric_migrate_trigger/requirements.txt (capture: captured) — dependency clues: boto3
- sam/migrate_metric/requirements.txt (capture: captured)
- sam/tests/requirements.txt (capture: captured) — dependency clues: boto3, pytest, requests
- sam/timeshift/requirements.txt (capture: captured) — dependency clues: isodate

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-04-02T20:23:07Z
- Last pushed: 2026-02-04T20:47:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-metric-archivist-timeshift)
- [README](https://github.com/aws-samples/sample-metric-archivist-timeshift/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-metric-archivist-timeshift/issues)
- [Releases](https://github.com/aws-samples/sample-metric-archivist-timeshift/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
