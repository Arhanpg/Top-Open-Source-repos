# aws-samples/sample-ecs-mcp-server

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ecs-mcp-server](https://github.com/aws-samples/sample-ecs-mcp-server)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ecs-mcp-server/blob/main/README.md)
- README blob SHA: 4242173e7c12762c38dbe1f784b518862878d6a4
- README bytes captured: 4608
- README truncated at capture limit: False
- Repository ID: 1050131101
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how to deploy an Agentic AI architecture using AWS Fargate for Amazon ECS with AWS CDK. The sample features an AI Service that connects to multiple Model Context Protocol (MCP) servers to perform various actions

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:50:01+00:00

### Short excerpt (up to 300 words)

> To deploy this sample Node.js installed in your See CONTRIBUTING for more

### README headings

- ECS MCP Server Sample
- High Level Architecture
- Details
- Prerequisites
- Getting started
- install dependencies
- login to the public ECR registry to allow download base images
- bootstrap your AWS environment (in case you haven't done it yet)
- deploy the CDK Stack into your account
- Testing
- or use the following to directly get the value
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting started

> To deploy this sample

### Technology and requirements: Prerequisites

> Node.js installed in your

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 21,153 |
| Python | 2,445 |
| Dockerfile | 942 |
| JavaScript | 583 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- services/ai-agent/Dockerfile (capture: captured)
- services/ai-agent/requirements.txt (capture: captured) — dependency clues: fastapi, strands-agents, strands-agents-tools
- services/mcp-one/Dockerfile (capture: captured)
- services/mcp-one/requirements.txt (capture: captured) — dependency clues: mcp
- services/mcp-two/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-08-19T22:29:06Z
- Last pushed: 2026-04-07T20:33:39Z
- Topics: agentic-ai, genai, generative-ai, mcp, mcp-client, mcp-server

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ecs-mcp-server)
- [README](https://github.com/aws-samples/sample-ecs-mcp-server/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ecs-mcp-server/issues)
- [Releases](https://github.com/aws-samples/sample-ecs-mcp-server/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
