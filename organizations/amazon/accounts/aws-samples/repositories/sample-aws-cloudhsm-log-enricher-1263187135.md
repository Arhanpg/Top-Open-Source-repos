# aws-samples/sample-aws-cloudhsm-log-enricher

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-cloudhsm-log-enricher](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher/blob/main/README.md)
- README blob SHA: 5b633f6fe4c6bdda9d7ae561e185918cefaad10e
- README bytes captured: 12390
- README truncated at capture limit: False
- Repository ID: 1263187135
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless solution that enriches AWS CloudHSM audit logs with human-readable user identity and outputs structured JSON — designed for FSI (Financial Services Industry) customers where completeness, correctness, and zero log loss are non-negotiable.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:27:59+00:00

### Short excerpt (up to 300 words)

> This enricher is built Terraform >= 1.5 Python

### README headings

- AWS CloudHSM Log Enricher
- Problem
- Raw Log Example — Login (has User Name)
- Raw Log Example — Crypto Operation (no User Name)
- Solution
- Design Principles
- Zero Log Loss
- Ordering Guarantees
- At-Least-Once Delivery (Never At-Most-Once)
- Correctness Over Performance
- Encryption at Rest
- Enrichment Logic
- Enrichment Status
- Enriched Output Examples
- Login Event (fully enriched)
- Crypto Operation (enriched via lookup)
- Crypto Operation (partial — user mapping not yet available)
- Deployment
- Prerequisites
- Deploy
- Initialize Terraform
- Deploy with AWS-managed encryption
- Deploy with Customer Managed Key (CMK)
- Destroy
- DynamoDB table and destination log group are protected by prevent_destroy
- Development
- Setup
- Run tests
- Project Structure
- Monitoring

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Design Principles

> This enricher is built

### Technology and requirements: Prerequisites

> Terraform >= 1.5 Python

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,522 |
| HCL | 11,967 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-16T15:25:03Z
- Last pushed: 2026-06-16T15:17:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher)
- [README](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher/issues)
- [Releases](https://github.com/aws-samples/sample-aws-cloudhsm-log-enricher/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
