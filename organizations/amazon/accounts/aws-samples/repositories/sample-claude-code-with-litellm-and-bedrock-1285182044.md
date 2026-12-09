# aws-samples/sample-claude-code-with-litellm-and-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-claude-code-with-litellm-and-bedrock](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock/blob/main/README.md)
- README blob SHA: 443684217ceb26799507150e6d74d45edccc8883
- README bytes captured: 24859
- README truncated at capture limit: False
- Repository ID: 1285182044
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy LiteLLM (open-source) on ECS Fargate to use Claude Code with Amazon Bedrock models, including per-user limits, team budgets, usage logs and granular cost tracking. Available to deploy with AWS CDK or Terraform, in public (CloudFront) or internal (VPC-only) modes.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:42:48+00:00

### Short excerpt (up to 300 words)

> See docs/architecture.md for detailed Bedrock model access must **What the stack already

### README headings

- claude-code-with-litellm-and-bedrock
- Architecture
- Public mode (default)
- Internal mode
- Prerequisites
- Option A — Deploy with CDK
- Public mode (CloudFront + internal ALB) — the default
- Internal mode (internal ALB + EC2 Instance Connect bastion)
- CDK context options
- Destroy (CDK)
- Option B — Deploy with Terraform
- Public mode (default)
- Internal mode
- Terraform variables
- Destroy (Terraform)
- Outputs
- Connecting Claude Code
- 1. Reach the endpoint
- 2. Create a virtual key
- 3. Point Claude Code at the virtual key
- ANTHROPIC_BASE_URL is already exported from step 1
- LiteLLM admin UI
- => {"username":"admin","password":"..."}
- Adding or changing models
- Auto scaling
- Resource tagging
- Cost
- Security
- cdk-nag suppressions
- Checkov suppressions (Terraform)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> See docs/architecture.md for detailed

### Technology and requirements: Prerequisites

> Bedrock model access must

### Limitations and security: Security

> **What the stack already

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 54,334 |
| TypeScript | 44,236 |
| Shell | 10,751 |
| JavaScript | 1,739 |
| Dockerfile | 1,044 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-11-02T15:14:24Z
- Last pushed: 2026-07-03T12:56:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock)
- [README](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-claude-code-with-litellm-and-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
