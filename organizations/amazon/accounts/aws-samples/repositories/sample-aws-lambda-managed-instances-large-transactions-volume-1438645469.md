# aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume/blob/main/README.md)
- README blob SHA: e2b94f86eb1d0e2f3873459e3bbe9c755d7cacde
- README bytes captured: 16635
- README truncated at capture limit: False
- Repository ID: 1438645469
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how AWS Lambda Managed Instances handles predictable traffic bursts

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:48:47+00:00

### Short excerpt (up to 300 words)

> A spike-tolerant ticketing system **Validated at 40,000 TPS Three LMI-backed Lambda handlers **AWS CLI v2** configured This is a **reference

### README headings

- Concert Ticketing on AWS Lambda Managed Instances
- What is This Project?
- Key Features
- Architecture
- Prerequisites
- Project Structure
- Deployment
- Option 1: Automated (recommended)
- Option 2: Manual
- Optional: enable the AWS Budgets alarm
- Peak-load testing
- Local Handler Testing
- From ticketing-app/
- Invoke a handler with an inline event on stdin
- Testing the API
- Fire a burst
- View results
- Interactive demo UI
- In demo-ui/config.js, set SIMULATION_API_URL to your simulation endpoint and start the UI
- Serving on http://localhost:8000/
- Pre-warming for a Scheduled Event
- Pre-warm all three handlers a few minutes before the on-sale opens
- Scale back down to the deploy defaults after the window closes
- Cleanup
- Cost
- Security
- Contributors
- Support
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is This Project?

> A spike-tolerant ticketing system

### Features and capabilities: Key Features

> **Validated at 40,000 TPS

### Architecture and design: Architecture

> Three LMI-backed Lambda handlers

### Technology and requirements: Prerequisites

> **AWS CLI v2** configured

### Limitations and security: Security

> This is a **reference

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 103,070 |
| Shell | 23,917 |
| HTML | 15,276 |
| JavaScript | 13,500 |
| CSS | 455 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- ticketing-app/src/queue_position/requirements.txt (capture: captured) — dependency clues: redis

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-29T18:49:31Z
- Last pushed: 2026-11-19T21:22:40Z
- Topics: api-gateway, aws, aws-lambda, dynamodb, elasticache, lambda, lambda-managed-instances

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume)
- [README](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume/issues)
- [Releases](https://github.com/aws-samples/sample-aws-lambda-managed-instances-large-transactions-volume/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
