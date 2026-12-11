# aws-samples/sample-sports-agentcore-tidb

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sports-agentcore-tidb](https://github.com/aws-samples/sample-sports-agentcore-tidb)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sports-agentcore-tidb/blob/main/README.md)
- README blob SHA: 1e1d52e5cd3ce28e3ff5338aeb55cfc6f9cffbc0
- README bytes captured: 8916
- README truncated at capture limit: False
- Repository ID: 1149882698
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:18:10+00:00

### Short excerpt (up to 300 words)

> cd infra && npm ┌─────────────────┐ ┌──────────────────┐ ┌─────────────┐ │ AWS CLI configured with See CONTRIBUTING for more

### README headings

- Sports Agent on Amazon Bedrock AgentCore
- Architecture
- Project Structure
- Prerequisites
- Setup
- 1. Install dependencies
- 2. Configure local environment
- Edit .env with your TiDB credentials
- 3. Initialize the database
- 4. Create your Sports data files
- 5. Load data into TiDB
- Ensure AWS credentials are configured (via aws configure, IAM role, or env vars)
- Load playoff data (matchups, injuries, odds)
- 5. Deploy infrastructure
- 6. Configure secrets
- 7. Build and push Docker image
- 8. Test the deployment
- Standard invocation
- Streaming invocation (real-time output)
- Local Development
- Run the agent locally
- Test locally
- Standard response
- Streaming response (SSE)
- With debug info
- Data Loading
- Required data files (create your own)
- Expected JSON structures
- Load scripts
- Load playoff data (matchups, injuries, odds) - requires AWS credentials

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> cd infra && npm

### Architecture and design: Architecture

> ┌─────────────────┐ ┌──────────────────┐ ┌─────────────┐ │

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 55,270 |
| Shell | 780 |
| JavaScript | 665 |
| Dockerfile | 468 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- nfl-db/Dockerfile (capture: captured)
- nfl-db/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-secrets-manager, @aws-sdk/credential-provider-node, @aws-sdk/credential-providers, @hono/node-server, @strands-agents/sdk, @types/aws4, @types/node, aws4, csv-parse, dotenv, drizzle-kit, drizzle-orm, hono, mysql2, tsup, tsx, typescript, zod

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-07-23T17:24:07Z
- Last pushed: 2026-10-21T01:26:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sports-agentcore-tidb)
- [README](https://github.com/aws-samples/sample-sports-agentcore-tidb/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sports-agentcore-tidb/issues)
- [Releases](https://github.com/aws-samples/sample-sports-agentcore-tidb/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
