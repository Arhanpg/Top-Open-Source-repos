# aws-samples/sample-secure-lakehouse-with-format-preserving-encryption

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-secure-lakehouse-with-format-preserving-encryption](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption/blob/main/README.md)
- README blob SHA: 9a6a115c4bafae06891aa6c52b30f31b611808ec
- README bytes captured: 26463
- README truncated at capture limit: False
- Repository ID: 1263874475
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:04:24+00:00

### Short excerpt (up to 300 words)

> AWS does not natively ┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌────────────────┐ Terraform >= 1.10.0 AWS

### README headings

- AWS Encryption Blog Sample
- Overview
- Architecture
- Pipeline Flow
- Project Structure
- Prerequisites
- Getting Started
- 1. Bootstrap the State Bucket
- 2. Initialize Terraform
- 3. Validate terraform
- 4. Set the Quarantine Bucket Roles
- arn:aws:sts::111122223333:assumed-role/<role-name>/<session-name>
- arn:aws:iam::111122223333:role/<path>/<role-name>
- 5. Plan terraform
- 6. Apply terraform
- 7. Seed FPE Key Material (one-time)
- 8. Test the Pipeline
- Cleanup
- Common Commands
- Format code
- Validate configuration
- How Encryption Works
- API Authorization
- Network boundary — API Gateway resource policy
- Identity — AWS_IAM authorization
- The `X-Vault-*` headers are not credentials
- Encrypt and decrypt are granted separately
- Who can decrypt
- Handling the Plaintext Window
- Treatment Contract

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> AWS does not natively

### Architecture and design: Architecture

> ┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌────────────────┐

### Technology and requirements: Prerequisites

> Terraform >= 1.10.0 AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 149,638 |
| Python | 87,946 |
| Shell | 7,630 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- modules/packager-layer/assets/requirements.txt (capture: captured) — dependency clues: PyYAML, requests
- modules/ingestion-layer/assets/glue_encryption/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, requests
- modules/vault-transform-service/assets/encryption_api/requirements.txt (capture: captured) — dependency clues: ff3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-29T10:57:41Z
- Last pushed: 2026-10-28T11:17:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption)
- [README](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption/issues)
- [Releases](https://github.com/aws-samples/sample-secure-lakehouse-with-format-preserving-encryption/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
