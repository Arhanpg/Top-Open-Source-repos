# aws-samples/sample-agentcore-china-regions-memory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-china-regions-memory](https://github.com/aws-samples/sample-agentcore-china-regions-memory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-china-regions-memory/blob/main/README.md)
- README blob SHA: 8caae15a5aa846b116dc932b40f7c80b99c53a33
- README bytes captured: 13285
- README truncated at capture limit: False
- Repository ID: 1483208609
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Self-hosted, API-compatible AgentCore Memory for the AWS China Regions: short-term and long-term memory (semantic, user preference, summary, episodic) for agents on Amazon Bedrock AgentCore Runtime, behind a private API Gateway with IAM. Sample code, not for production use.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:59:10+00:00

### Short excerpt (up to 300 words)

> 1. Deploy the build **Only Memory is taken The service implements the

### README headings

- sample-agentcore-china-regions-memory
- Disclaimer
- Why this project
- 1. Compatible with the global API: small changes to move here, small changes to move back
- 2. No impact on other AgentCore components
- 3. Data stays inside your VPC
- How it is built
- Compatibility
- Documentation
- Repository layout
- Quick start
- Local tests (no AWS needed)
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> 1. Deploy the build

### Architecture and design: 2. No impact on other AgentCore components

> **Only Memory is taken

### Limitations and security: Compatibility

> The service implements the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 171,488 |
| TypeScript | 39,861 |
| Shell | 2,927 |
| Dockerfile | 1,671 |
| JavaScript | 152 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- sdk/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, pytest
- sdk/setup.py (capture: captured)
- components/memory/Dockerfile (capture: captured)
- components/memory/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, fastapi, httpx, mem0ai, openai, pgserver, psycopg, psycopg-pool, pytest, uvicorn
- examples/memory-cs-agent/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-04T14:09:02Z
- Last pushed: 2026-12-04T14:10:42Z
- Topics: agent-memory, amazon-bedrock-agentcore, aws-cdk, aws-china-regions, langgraph, mem0, sample, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-china-regions-memory)
- [README](https://github.com/aws-samples/sample-agentcore-china-regions-memory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-china-regions-memory/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-china-regions-memory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
