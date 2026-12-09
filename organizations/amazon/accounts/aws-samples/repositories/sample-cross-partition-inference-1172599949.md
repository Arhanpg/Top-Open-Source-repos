# aws-samples/sample-cross-partition-inference

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cross-partition-inference](https://github.com/aws-samples/sample-cross-partition-inference)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cross-partition-inference/blob/main/README.md)
- README blob SHA: 501b5dac48aa9588db1aca9b22ba36ab0041a539
- README bytes captured: 12989
- README truncated at capture limit: False
- Repository ID: 1172599949
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enable Amazon Bedrock inference across AWS partitions — securely access commercial-region AI models from AWS GovCloud (US).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:44:24+00:00

### Short excerpt (up to 300 words)

> See the examples/ directory ┌─────────────────────────────────────┐ │ AWS GovCloud AWS CLI v2 configured **Service-specific credentials** with bearer

### README headings

- Cross Partition Inference from AWS GovCloud (US)
- What This Sample Demonstrates
- What This Sample Does NOT Demonstrate
- Architecture
- Quick Start
- Prerequisites
- Deploy in 3 Steps
- 1. Clone the repository
- 2. Deploy infrastructure
- 3. Test the deployment
- Open the Frontend URL from deployment outputs
- Reusable Library Components
- `bedrock_client.py` - Bedrock API Client
- Use service-specific credentials (bearer token auth handled automatically)
- `credential_manager.py` - Secrets Manager Integration
- Check if rotation needed
- `rotation_lambda.py` - Credential Rotation
- Integration Examples
- Key Features
- 🔐 Security
- 📦 Framework-Agnostic Design
- 🔄 Automatic Credential Rotation
- Project Structure
- Usage
- Using the Deployed Demo
- Integrating into Your Application
- Security
- Cost Estimate
- Cleanup
- Documentation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Integration Examples

> See the examples/ directory

### Architecture and design: Architecture

> ┌─────────────────────────────────────┐ │ AWS GovCloud

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: 🔐 Security

> **Service-specific credentials** with bearer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 147,338 |
| JavaScript | 60,760 |
| PowerShell | 47,988 |
| HTML | 15,728 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-05-12T13:34:09Z
- Last pushed: 2026-05-12T13:24:04Z
- Topics: amazon-bedrock, amazon-web-services, aws, govcloud, large-language-models

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cross-partition-inference)
- [README](https://github.com/aws-samples/sample-cross-partition-inference/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cross-partition-inference/issues)
- [Releases](https://github.com/aws-samples/sample-cross-partition-inference/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
