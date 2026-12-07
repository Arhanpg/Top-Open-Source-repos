# aws-samples/sample-agentic-disaster-recovery

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-disaster-recovery](https://github.com/aws-samples/sample-agentic-disaster-recovery)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-disaster-recovery/blob/main/README.md)
- README blob SHA: 78cf4fbcc6b4e9fb9970452e54a19b6021faadd2
- README bytes captured: 11608
- README truncated at capture limit: False
- Repository ID: 1299351099
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:10:46+00:00

### Short excerpt (up to 300 words)

> ./deploy.sh On the **first Linux/Mac based OS (Windows:

### README headings

- Agentic Disaster Recovery
- Prerequisites
- Quick Start — one command
- Deployment steps
- 1. Terraform variables
- 2. Package the agents
- 3. Control Panel UI image (only if `cp_enabled = true`)
- then pass -var "cp_container_image=$ECR_URL:<tag>" to the apply below
- 4. Terraform apply
- 5. Register Control Panel operators (only if `cp_enabled = true`)
- From the repo root, after terraform apply:
- Testing Sub-Agents
- Readiness Agent
- Infrastructure Agent
- Code Agent
- Invoking the Coordination Agent

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start — one command

> ./deploy.sh On the **first

### Technology and requirements: Prerequisites

> Linux/Mac based OS (Windows:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 623,652 |
| HCL | 110,051 |
| HTML | 97,415 |
| JavaScript | 49,858 |
| CSS | 43,909 |
| Shell | 40,769 |
| Dockerfile | 3,589 |
| Makefile | 1,354 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/call_aws_api_tool/requirements.txt (capture: captured) — dependency clues: boto3
- app/call_aws_api_write_tool/requirements.txt (capture: captured) — dependency clues: boto3
- app/call_cfn_api_tool/requirements.txt (capture: captured) — dependency clues: boto3
- app/call_tf_cloud_api_tool/requirements.txt (capture: captured) — dependency clues: boto3, urllib3
- app/code_agent/Dockerfile (capture: captured)
- app/code_agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, mcp, requests, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-02T20:25:23Z
- Last pushed: 2026-12-01T08:00:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-disaster-recovery)
- [README](https://github.com/aws-samples/sample-agentic-disaster-recovery/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-disaster-recovery/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-disaster-recovery/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
