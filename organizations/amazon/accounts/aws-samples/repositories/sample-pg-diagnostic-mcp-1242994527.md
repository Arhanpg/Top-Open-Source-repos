# aws-samples/sample-pg-diagnostic-mcp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pg-diagnostic-mcp](https://github.com/aws-samples/sample-pg-diagnostic-mcp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pg-diagnostic-mcp/blob/main/README.md)
- README blob SHA: b5a1b95a57e82eac90af7b821ce8bed76787acb7
- README bytes captured: 10469
- README truncated at capture limit: False
- Repository ID: 1242994527
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:11:01+00:00

### Short excerpt (up to 300 words)

> **16 diagnostic tools** — DevOps Agent → API AWS CLI v2.34+ AgentCore

### README headings

- pg-diagnose-mcp
- Features
- Architecture
- Quick Start
- Prerequisites
- 1. Deploy Infrastructure
- 2. Deploy AgentCore MCP Server
- Edit .bedrock_agentcore.yaml:
- ecr_repository: <from CloudFormation output EcrRepositoryUri>
- network_mode: VPC
- security_groups: [<from CloudFormation output SecurityGroupId>]
- subnets: [<your supported AZ subnets>]
- 3. Update Lambda with AgentCore ARN
- 4. Deploy Lambda Code
- 5. Create Database User (on each PostgreSQL instance)
- 6. Add Databases
- 7. Test
- 8. Register with DevOps Agent
- Managing Databases
- Add a database
- Remove from MCP (keep secret)
- Remove permanently
- Tool Reference
- Security
- Data Exposure
- Cost
- Cleanup
- Remove DevOps Agent association
- Destroy AgentCore
- Delete CloudFormation stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **16 diagnostic tools** —

### Architecture and design: Architecture

> DevOps Agent → API

### Technology and requirements: Prerequisites

> AWS CLI v2.34+ AgentCore

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 51,441 |
| Shell | 6,814 |
| Dockerfile | 197 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mcp-server/Dockerfile (capture: captured)
- mcp-server/requirements.txt (capture: captured) — dependency clues: boto3, pg8000

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-05-27T02:49:38Z
- Last pushed: 2026-05-27T02:49:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pg-diagnostic-mcp)
- [README](https://github.com/aws-samples/sample-pg-diagnostic-mcp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pg-diagnostic-mcp/issues)
- [Releases](https://github.com/aws-samples/sample-pg-diagnostic-mcp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
