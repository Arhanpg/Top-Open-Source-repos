# aws-samples/sample-least-privilege-iam-for-ai-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-least-privilege-iam-for-ai-agents](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents/blob/main/README.md)
- README blob SHA: b6b361f9d06232ed98b421ae21b10ec2de6a673b
- README bytes captured: 10169
- README truncated at capture limit: False
- Repository ID: 1340710144
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:47:15+00:00

### Short excerpt (up to 300 words)

> This project tackles two ✅ Observes real agent ┌─────────────────────────────────────────────────────────────────────┐ │ Agent Runtime Node.js 20+ AWS CLI See SECURITY.md for security

### README headings

- Agentic IAM Tool — Self-Updating IAM Policy Generator + Agent Reasoning Tracer
- Overview
- Architecture
- Problem 1: Agentic IAM Policy Generator
- Commands
- Observe agent behavior (collects CloudTrail events)
- Generate least-privilege policy
- Detect drift (over/under-permissioned)
- Self-update action database
- Full report
- Key Features
- Problem 2: Agent Reasoning Tracer
- Commands
- View a specific trace
- Analyze recent traces
- Compare two traces (debug non-determinism)
- View/configure alert rules
- Key Features
- Self-Update Mechanism
- Update IAM action database (Problem 1)
- Checks freshness automatically before policy generation
- Warns if action DB is > 7 days old
- Errors if > 30 days old
- Kiro Features Demonstrated
- Project Structure
- Getting Started
- Prerequisites
- Installation
- Problem 1
- Problem 2

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project tackles two

### Features and capabilities: Key Features

> ✅ Observes real agent

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ Agent Runtime

### Technology and requirements: Prerequisites

> Node.js 20+ AWS CLI

### Limitations and security: Security

> See SECURITY.md for security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 60,663 |
| JavaScript | 14,013 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/better-sqlite3, @types/node, better-sqlite3, chalk, tsx, typescript
- problem-1-iam-scoping/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudtrail, @aws-sdk/client-iam, @aws-sdk/client-sts, @types/better-sqlite3, @types/node, better-sqlite3, chalk, commander, eslint, tsx, typescript, vitest
- problem-2-observability/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-cloudwatch, @aws-sdk/client-dynamodb, @aws-sdk/client-sns, @aws-sdk/lib-dynamodb, @types/node, chalk, commander, tsx, typescript, vitest
- problem-1-iam-scoping/infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-25T01:50:14Z
- Last pushed: 2026-10-18T21:48:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents)
- [README](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents/issues)
- [Releases](https://github.com/aws-samples/sample-least-privilege-iam-for-ai-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
