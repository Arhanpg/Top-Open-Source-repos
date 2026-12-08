# aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws/blob/main/README.md)
- README blob SHA: 3e75fdb9a9fc8a7e65b4609c7e7d8c3f38bb3342
- README bytes captured: 13709
- README truncated at capture limit: False
- Repository ID: 1347101382
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:07:36+00:00

### Short excerpt (up to 300 words)

> This repository provides **automated pip install -r requirements.txt 1. **Landing Zone Guardrails** Ensure your AWS credentials See CONTRIBUTING.md for more

### README headings

- GxP Compliance Automation on AWS
- Overview
- Architecture
- Architecture Diagram
- Architecture Flow
- Prerequisites
- Deployment
- Step 1: Deploy KMS Key
- Step 2: Deploy Compliant Storage Building Block
- Step 3: Deploy AWS Config Conformance Pack
- Step 4: Deploy E-Signature Stack
- Step 5: Package and Deploy IQ Verification Lambda
- Install dependencies
- Package with SAM
- Deploy
- Step 6: Deploy Validation Pipeline
- Step 7: Package and Deploy Drift Detection Stack
- Package the Lambda and upload it to the artifact bucket
- Testing
- Unit Tests
- Install test dependencies
- Run all unit tests
- Run specific test module
- Integration Tests
- Run integration tests against deployed stacks
- Run e-signature workflow tests
- Compliance Verification
- Verify Config conformance pack compliance
- Cleanup
- 1. Delete drift detection stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository provides **automated

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture Flow

> 1. **Landing Zone Guardrails**

### Technology and requirements: Prerequisites

> Ensure your AWS credentials

### Limitations and security: Security

> See CONTRIBUTING.md for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 148,331 |
| Makefile | 6,208 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- src/drift-detection/requirements.txt (capture: captured) — dependency clues: boto3
- src/e-signature/requirements.txt (capture: captured) — dependency clues: boto3
- src/iq-verification/requirements.txt (capture: captured) — dependency clues: boto3
- src/rtm-generator/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-03T17:14:31Z
- Last pushed: 2026-09-03T17:08:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws)
- [README](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-automated-gxp-compliance-and-security-controls-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
