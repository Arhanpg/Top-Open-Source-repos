# aws-samples/sample-bedrock-cost-controls

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-cost-controls](https://github.com/aws-samples/sample-bedrock-cost-controls)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-cost-controls/blob/main/README.md)
- README blob SHA: 5a33994f8f56207ec819720423ea836f334e15a2
- README bytes captured: 39779
- README truncated at capture limit: False
- Repository ID: 1330299960
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:38:23+00:00

### Short excerpt (up to 300 words)

> python -m venv .venv flowchart LR Dev["Any IAM AWS CDK v2 CLI See CONTRIBUTING for more

### README headings

- Bedrock Cost Controls — Near Real-Time Per-User Enforcement
- The Challenge
- What This Solution Does
- What It Costs to Run
- Architecture
- How It Works
- Scope and Limitations
- This is a detective control, not a preventive one
- Hard dependency: model invocation logging
- Coverage gaps
- Accuracy caveats
- How Cost Is Calculated
- Cache writes are billed by TTL
- Where the rates come from
- Enforcement and Shared Roles
- Prerequisites
- Project Structure
- Deployment
- 1. Install dependencies
- macOS / Linux
- Windows PowerShell
- To also run the unit tests:
- 2. Bootstrap CDK (first time per account and Region)
- 3. Enable Bedrock model invocation logging
- 4. Review the change set, then deploy
- Context Parameters
- 5. Seed pricing, then sync — in that order
- 5a. Seed: bootstrap pricing with derived cache rates, plus the DEFAULT budget row
- 5b. Sync: replace derived rates with real Price List API rates where available
- models with no cache rates

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> python -m venv .venv

### Architecture and design: Architecture

> flowchart LR Dev["Any IAM

### Technology and requirements: Prerequisites

> AWS CDK v2 CLI

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 137,458 |
| Jupyter Notebook | 74,424 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-04T17:32:23Z
- Last pushed: 2026-09-04T17:33:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-cost-controls)
- [README](https://github.com/aws-samples/sample-bedrock-cost-controls/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-cost-controls/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-cost-controls/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
