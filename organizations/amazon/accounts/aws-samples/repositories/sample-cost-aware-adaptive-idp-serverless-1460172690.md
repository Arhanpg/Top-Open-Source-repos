# aws-samples/sample-cost-aware-adaptive-idp-serverless

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cost-aware-adaptive-idp-serverless](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless/blob/main/README.md)
- README blob SHA: 9ec0a38c1044d9675a824e278a2ee7fc53ccd371
- README bytes captured: 77777
- README truncated at capture limit: False
- Repository ID: 1460172690
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:38:00+00:00

### Short excerpt (up to 300 words)

> Code comments cite these You deploy this into This sample optimizes for

### README headings

- Cost-Aware Adaptive IDP using Serverless on AWS
- Core ideas
- At a glance
- Important callouts
- Why this exists: the hidden cost of IDP
- The core idea: spend on AI only when needed
- How the cascade works
- Architecture
- Service mapping
- Spatial memory: why it gets cheaper over time
- Compliance verdicts and review
- Provable savings: provenance in every record
- Open-table sink: Amazon S3 Tables (managed Apache Iceberg)
- The Iceberg table schema (14 columns)
- Fields and schema evolution (no predefinition needed)
- The cost model
- Configuration reference
- Industry packs
- Changing fields or document types after deployment (config vs. infrastructure)
- 1. Pull the current definition to a file
- 2. Edit construction.json — add to linking_keys / compliance_rules /
- value_at_risk_weights, or add a new document_types entry.
- 3. Write it back (jq -Rs JSON-encodes the file as the definition string)
- Deploy
- Prerequisites
- Steps
- 1. Environment
- 2. One-time prerequisites (bootstrap + S3 Tables integration + deps layer)
- 3. Enable Bedrock model access + BDA profile in the console (see Prerequisites)
- 4. Deploy (default pack is construction; pass -c idp:packName=<name> for another)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Threat model summary

> Code comments cite these

### Technology and requirements: Prerequisites

> You deploy this into

### Limitations and security: Limitations and non-production notes

> This sample optimizes for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 487,616 |
| Shell | 22,730 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyYAML, aws-cdk-lib, constructs
- src/deps_layer/requirements.txt (capture: captured) — dependency clues: PyYAML, aws-durable-execution-sdk-python, pypdf

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-24T17:42:23Z
- Last pushed: 2026-11-24T17:31:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless)
- [README](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless/issues)
- [Releases](https://github.com/aws-samples/sample-cost-aware-adaptive-idp-serverless/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
