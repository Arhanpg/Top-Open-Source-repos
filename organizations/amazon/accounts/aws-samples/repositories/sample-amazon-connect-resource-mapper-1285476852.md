# aws-samples/sample-amazon-connect-resource-mapper

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-connect-resource-mapper](https://github.com/aws-samples/sample-amazon-connect-resource-mapper)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-connect-resource-mapper/blob/main/README.md)
- README blob SHA: c0ed60a005b8a56a6788a2a8539935631198a100
- README bytes captured: 19365
- README truncated at capture limit: False
- Repository ID: 1285476852
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Map Amazon Connect instance topology (phone numbers → TDGs → contact flows → Lambdas → API quotas) and predict which rate limits will breach before migration waves.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:03:09+00:00

### Short excerpt (up to 300 words)

> Phone Numbers → Contact pip install boto3 ┌─────────────────────────────────────────────────────────────────┐ │ COLLECTION PHASE **Python 3.9+** (check with **Phone Number → Contact

### README headings

- Amazon Connect Resource Mapper
- Why This Exists
- Who This Is For
- FAQ
- What It Does
- Prerequisites
- Quick Start — First Result in 60 Seconds
- 1. Install
- 2. Run (replace with your instance ID)
- 3. Open the dashboard
- Example Output
- `connect-resource-map.json` (resource graph)
- `connect-quota-impact-model.json` (predictive model)
- `connect-dashboard.html`
- Understanding the Model
- The Formula
- Example
- When to File a Quota Increase
- Required IAM Permissions
- CLI Options
- Operations Dashboard
- Setup: `line-config.json`
- Option A: Manual Configuration
- Option B: Tag-Based Auto-Discovery
- Tag a contact flow
- Tag a phone number
- Without `line-config.json`
- Live Refresh (Optional)
- Running Tests
- How It Works (Architecture)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> Phone Numbers → Contact

### Getting started and usage: 1. Install

> pip install boto3

### Architecture and design: How It Works (Architecture)

> ┌─────────────────────────────────────────────────────────────────┐ │ COLLECTION PHASE

### Technology and requirements: Prerequisites

> **Python 3.9+** (check with

### Limitations and security: Limitations

> **Phone Number → Contact

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 181,193 |
| Shell | 4,364 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-07-08T23:52:22Z
- Last pushed: 2026-07-08T23:52:17Z
- Topics: amazon-connect, aws, capacity-planning, contact-center, migration, quota-management, service-quotas

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-connect-resource-mapper)
- [README](https://github.com/aws-samples/sample-amazon-connect-resource-mapper/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-connect-resource-mapper/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-connect-resource-mapper/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
