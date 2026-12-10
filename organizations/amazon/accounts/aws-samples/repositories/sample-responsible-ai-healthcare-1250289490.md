# aws-samples/sample-responsible-ai-healthcare

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-responsible-ai-healthcare](https://github.com/aws-samples/sample-responsible-ai-healthcare)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-responsible-ai-healthcare/blob/main/README.md)
- README blob SHA: f0212d91c5054b63330804ec51562070521cb86a
- README bytes captured: 51772
- README truncated at capture limit: False
- Repository ID: 1250289490
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample Application on Responsible AI

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:18:25+00:00

### Short excerpt (up to 300 words)

> This repository provides a pip install -r requirements.txt The system has two **AWS Account** with permissions **Network isolation**: All compute

### README headings

- Responsible AI for Healthcare Diagnostics on AWS
- Overview
- Architecture
- High-Level Design
- Low-Level Design
- AWS Services Used
- Prerequisites
- Regional availability
- Quick Start
- 1. Clone the repository
- 2. Create a Python virtual environment
- 3. Install dependencies
- 4. Configure environment variables
- Edit .env with your AWS account ID and S3 bucket name, then source it:
- 5. Configure Terraform variables
- Edit infra/terraform.tfvars with your values
- 5b. Configure the AgentCore deployment target (needed for step 8 / docs/deployment.md)
- Edit it and replace 123456789012 with your own AWS account id
- 6. Deploy infrastructure
- 7. Complete post-Terraform setup (see docs/deployment.md for full details)
- 8. Run the demos (from project root)
- Configuration
- Environment Variables
- Terraform Variables
- Deployment
- Deploy with Terraform
- Initialize providers
- Preview changes
- Apply infrastructure
- Verify Deployment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository provides a

### Getting started and usage: 3. Install dependencies

> pip install -r requirements.txt

### Architecture and design: High-Level Design

> The system has two

### Technology and requirements: Prerequisites

> **AWS Account** with permissions

### Limitations and security: Security

> **Network isolation**: All compute

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 459,547 |
| HCL | 167,620 |
| TypeScript | 71,753 |
| Makefile | 6,615 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: bandit, mypy, pip-audit, pre-commit, pytest, pytest-cov, ruff
- requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, scikit-learn, starlette
- src/agent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, strands-agents
- src/agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, strands-agents
- src/bias_detection/requirements.txt (capture: captured) — dependency clues: mlflow-skinny, sagemaker-mlflow, shap

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-03T07:24:23Z
- Last pushed: 2026-11-03T07:24:20Z
- Topics: aws, gen-ai, responsible-ai

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-responsible-ai-healthcare)
- [README](https://github.com/aws-samples/sample-responsible-ai-healthcare/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-responsible-ai-healthcare/issues)
- [Releases](https://github.com/aws-samples/sample-responsible-ai-healthcare/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
