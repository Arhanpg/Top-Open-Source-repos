# aws-samples/sample-openclaw-aws-chatops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-openclaw-aws-chatops](https://github.com/aws-samples/sample-openclaw-aws-chatops)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-openclaw-aws-chatops/blob/main/README.md)
- README blob SHA: dbbc7664b561b0295fe895dfd9fefc9901384d37
- README bytes captured: 17037
- README truncated at capture limit: False
- Repository ID: 1174052837
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:43:02+00:00

### Short excerpt (up to 300 words)

> Internet → WAF (IP AWS CLI configured with The gateway runs AI

### README headings

- OpenClaw AWS ChatOps
- Table of Contents
- Architecture
- Key Design Decisions
- Tool Inventory
- Project Structure
- Prerequisites
- Deployment
- First-Time Full Deploy
- Step 1: Infrastructure (CFN)
- Step 2: MCP servers (CodeBuild builds + ECS deploy)
- Step 3: Gateway + Cognito
- Output:
- ╔══════════════════════════════════════════════════════════╗
- ║  Dashboard:  https://d1abc123.cloudfront.net             ║
- ║  Token:      a3f8...9d2b                                 ║
- ║  Username:   admin                                       ║
- ║  Password:   xK9m...pQ2w                                 ║
- ╚══════════════════════════════════════════════════════════╝
- Delete Environment
- Empty S3 buckets first (CFN cannot delete non-empty buckets)
- Delete all stacks (parent + children in reverse order)
- Operations
- Local Development
- Security
- Defense in Depth
- Network Isolation
- Authentication
- Gateway Security
- Recommendations for Production

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Internet → WAF (IP

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Gateway Security

> The gateway runs AI

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 297,023 |
| Shell | 70,789 |
| Dockerfile | 6,240 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- mcp-graphmem/Dockerfile (capture: captured)
- mcp-graphmem/package.json (capture: captured) — dependency clues: @aws-sdk/client-acm, @aws-sdk/client-cloudfront, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-ecs, @aws-sdk/client-efs, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-elasticache, @aws-sdk/client-eventbridge, @aws-sdk/client-iam, @aws-sdk/client-kms, @aws-sdk/client-lambda, @aws-sdk/client-opensearch, @aws-sdk/client-rds, @aws-sdk/client-route-53, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/client-ssm
- mcp-knowledge/Dockerfile (capture: captured)
- mcp-knowledge/package.json (capture: captured) — dependency clues: @aws-sdk/credential-provider-node, @modelcontextprotocol/sdk, @opensearch-project/opensearch, express, zod
- mcp-ops/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 1
- Last updated: 2026-07-15T07:33:46Z
- Last pushed: 2026-06-04T19:33:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-openclaw-aws-chatops)
- [README](https://github.com/aws-samples/sample-openclaw-aws-chatops/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-openclaw-aws-chatops/issues)
- [Releases](https://github.com/aws-samples/sample-openclaw-aws-chatops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
