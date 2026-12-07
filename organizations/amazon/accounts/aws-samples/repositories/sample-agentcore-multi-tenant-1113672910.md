# aws-samples/sample-agentcore-multi-tenant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-multi-tenant](https://github.com/aws-samples/sample-agentcore-multi-tenant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-multi-tenant/blob/main/README.md)
- README blob SHA: b158b5af1415344d725373a84840014fec66dc60
- README bytes captured: 24675
- README truncated at capture limit: False
- Repository ID: 1113672910
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Bedrock Agentcore sample illustrating multi tenancy

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:23:10+00:00

### Short excerpt (up to 300 words)

> This project implements a **Multi-Tenant Architecture**: Complete tenant Install all workspace dependencies: ╔═══════════════════════════════════════════════════════════════════════╗ ║ INTERNET AREA Sufficient service quotas for **VPC isolation**: OpenSearch in

### README headings

- AgentCore TypeScript Sample
- Overview
- Key Features
- Architecture
- Technology Stack
- Core Services
- Development Tools
- AWS Infrastructure
- Project Structure
- Prerequisites
- Required Software
- AWS Services Access
- AWS Account Requirements
- Installation
- 1. Clone the Repository
- 2. Install Dependencies
- 3. Build All Packages
- Deployment
- 1. Bootstrap CDK (First Time Only)
- 2. Deploy All Stacks
- 3. Configure Gateway Interceptor
- 4. Create Test Users
- Get User Pool ID from CDK outputs
- Create user for tenant-123
- Create user for tenant-456
- 5. Seed Sample Data (Optional)
- Get proxy endpoint from CDK outputs
- Create sample logs for tenant-123
- Create sample logs for tenant-456
- Usage

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project implements a

### Features and capabilities: Key Features

> **Multi-Tenant Architecture**: Complete tenant

### Getting started and usage: 2. Install Dependencies

> Install all workspace dependencies:

### Architecture and design: Architecture

> ╔═══════════════════════════════════════════════════════════════════════╗ ║ INTERNET AREA

### Technology and requirements: AWS Account Requirements

> Sufficient service quotas for

### Limitations and security: Network Security

> **VPC isolation**: OpenSearch in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 120,876 |
| Shell | 7,321 |
| Python | 6,880 |
| JavaScript | 5,364 |
| Dockerfile | 3,212 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, source-map-support, typescript
- packages/agent/Dockerfile (capture: captured)
- packages/agent/package.json (capture: captured) — dependency clues: @modelcontextprotocol/sdk, @strands-agents/sdk, @types/express, @types/node, dotenv, express, tsx, typescript, zod
- packages/infrastructure/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- packages/lambda/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/credential-provider-node, @opensearch-project/opensearch, @types/aws-lambda, @types/node, typescript
- packages/mcp-server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 2
- Last updated: 2026-09-23T23:25:14Z
- Last pushed: 2025-12-10T10:57:46Z
- Topics: agentcore, agentic-ai, aws, aws-bedrock, aws-bedrock-agentcore, multitenant, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-multi-tenant)
- [README](https://github.com/aws-samples/sample-agentcore-multi-tenant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-multi-tenant/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-multi-tenant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
