# aws-samples/sample-devops-agent-a2a-database-specialists

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-agent-a2a-database-specialists](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists/blob/main/README.md)
- README blob SHA: 4430afcf60ebd5984adc1d05e0d837988dd0f940
- README bytes captured: 21421
- README truncated at capture limit: False
- Repository ID: 1430488478
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample: AWS DevOps Agent delegates read-only RDS for Oracle and SQL Server on EC2 diagnostics over A2A to specialist agents on Amazon Bedrock AgentCore Runtime.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:13:36+00:00

### Short excerpt (up to 300 words)

> Purple components are the An AWS DevOps Agent Delegated troubleshooting is read-only.

### README headings

- Delegate database diagnostics from AWS DevOps Agent to AgentCore specialists over A2A
- Architecture
- How requests flow
- Contents
- Prerequisites
- Deploying
- then, to apply
- Testing
- Web app
- From the command line
- Invocation is asynchronous
- task["status"] -> COMPLETED
- newest record by createdAt holds the final assistant message
- Tools
- Required permissions
- A note on guardrails
- Safety model, stated plainly
- Verified behavior
- Engine coverage
- Limitations
- Two-account deployment
- Calling a specialist directly
- Discover what the specialist offers.
- SQL Server on EC2: requests are scoped by EC2 instance ID.
- RDS for Oracle: requests are scoped by DB instance identifier.
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Purple components are the

### Technology and requirements: Prerequisites

> An AWS DevOps Agent

### Limitations and security: Limitations

> Delegated troubleshooting is read-only.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 139,497 |
| Shell | 9,800 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- agentcore/oracle_a2a/requirements.txt (capture: captured) — dependency clues: a2a-sdk, aiohappyeyeballs, aiohttp, aiosignal, annotated-doc, annotated-types, anyio, attrs, bedrock-agentcore, boto3, botocore, certifi, cffi, charset-normalizer, click, cryptography, fastapi, frozenlist, google-api-core, google-auth
- agentcore/sqlserver_a2a/requirements.txt (capture: captured) — dependency clues: a2a-sdk, aiohappyeyeballs, aiohttp, aiosignal, annotated-doc, annotated-types, anyio, attrs, bedrock-agentcore, boto3, botocore, certifi, cffi, charset-normalizer, click, cryptography, fastapi, frozenlist, google-api-core, google-auth

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-23T14:35:35Z
- Last pushed: 2026-11-15T06:23:54Z
- Topics: a2a, agent2agent, amazon-bedrock-agentcore, amazon-rds, aws, aws-devops-agent, database-operations, oracle, sample-code, sql-server

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists)
- [README](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists/issues)
- [Releases](https://github.com/aws-samples/sample-devops-agent-a2a-database-specialists/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
