# aws-samples/sample-finops-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-finops-agent](https://github.com/aws-samples/sample-finops-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-finops-agent/blob/main/README.md)
- README blob SHA: 4c93024c2ce04d911c5f44f5db0862147b41dad2
- README bytes captured: 19814
- README truncated at capture limit: False
- Repository ID: 1182838300
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:15:14+00:00

### Short excerpt (up to 300 words)

> This deploys the AWS All Gateway targets are 1. **AWS Marketplace Subscription**

### README headings

- AWS FinOps Agent
- Architecture
- Deployment Modes
- Prerequisites
- Quick Start
- 1. Interactive setup wizard — prompts for every value, validates against AWS
- (STS/S3/Glue), and writes terraform/config/.env + terraform.tfvars.
- 2. Initialize and deploy
- 3. Get gateway endpoint
- Non-interactive (agent / CI): every answer as a flag, validated same as TTY mode
- Configuration Files
- terraform/config/.env
- terraform/config/terraform.tfvars
- CUR (Cost and Usage Report) Configuration - REQUIRED
- VPC: places Lambdas in a VPC with private subnets and 7 VPC endpoints
- (S3, STS, Logs, Athena, AWS Glue, Cost Explorer, Bedrock AgentCore)
- No NAT Gateway needed — all AWS API traffic goes through VPC endpoints
- vpc_cidr        = "10.0.0.0/24"         # Default: "10.0.0.0/24"
- Lambda concurrency and log retention
- lambda_reserved_concurrent_executions = 10   # Default: 10
- log_retention_in_days                 = 365  # Default: 365
- Identity Provider Setup
- Option A: Cognito M2M (default)
- Option B: Bring-your-own OIDC IdP (CUSTOM_JWT)
- OIDC Provider Setup
- Supported Identity Providers
- MCP Client Configuration
- Available Targets
- Documentation
- Testing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> This deploys the AWS

### Architecture and design: Architecture

> All Gateway targets are

### Technology and requirements: Prerequisites

> 1. **AWS Marketplace Subscription**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 160,366 |
| HCL | 83,852 |
| Makefile | 8,470 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 4
- Last updated: 2026-10-20T06:32:45Z
- Last pushed: 2026-06-03T23:44:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-finops-agent)
- [README](https://github.com/aws-samples/sample-finops-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-finops-agent/issues)
- [Releases](https://github.com/aws-samples/sample-finops-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
