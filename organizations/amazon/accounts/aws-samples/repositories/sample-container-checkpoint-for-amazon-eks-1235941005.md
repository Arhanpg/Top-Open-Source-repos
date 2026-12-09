# aws-samples/sample-container-checkpoint-for-amazon-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-container-checkpoint-for-amazon-eks](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks/blob/main/README.md)
- README blob SHA: 745e09933a5ccf35841fea6258bcb39be6794eab
- README bytes captured: 6285
- README truncated at capture limit: False
- Repository ID: 1235941005
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:29:12+00:00

### Short excerpt (up to 300 words)

> make install 1. Checkpoint agent receives An AWS account with TLS certificate verification using

### README headings

- Forensic container checkpointing on Amazon EKS
- Architecture
- Project structure
- Prerequisites
- Quick start
- Install CDK dependencies
- Bootstrap CDK (once per account/region)
- Deploy the full stack (~20 min)
- Configure kubectl
- Check status
- Trigger a checkpoint
- Forensic restore
- Pull and analyze a checkpoint
- Authenticate with ECR
- Pull the checkpoint image
- Save and extract for offline analysis
- Restore to a forensic cluster
- Security
- Clean up
- Related resources
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install CDK dependencies

> make install

### Architecture and design: Architecture

> 1. Checkpoint agent receives

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> TLS certificate verification using

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 26,296 |
| Go | 15,589 |
| Makefile | 5,404 |
| Dockerfile | 504 |
| JavaScript | 471 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- app/Dockerfile (capture: captured)
- app/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go, github.com/google/go-containerregistry
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v30, @aws-cdk/lambda-layer-kubectl-v34, @types/node, aws-cdk-lib, constructs, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-22T01:12:31Z
- Last pushed: 2026-05-12T06:06:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks)
- [README](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks/issues)
- [Releases](https://github.com/aws-samples/sample-container-checkpoint-for-amazon-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
