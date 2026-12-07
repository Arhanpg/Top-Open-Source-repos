# aws-samples/sample-agentic-sdlc-demo2

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-sdlc-demo2](https://github.com/aws-samples/sample-agentic-sdlc-demo2)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-sdlc-demo2/blob/main/README.md)
- README blob SHA: 2c5d433fc4b7d98313ae554bfa5b8fc87f547e2f
- README bytes captured: 22058
- README truncated at capture limit: False
- Repository ID: 1427501104
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agentic SDLC using Kiro

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:32:58+00:00

### Short excerpt (up to 300 words)

> The full step-by-step user User interactions flow entirely **AWS account** with administrator

### README headings

- Agentic SDLC Transformation
- Table of contents
- Why is this relevant?
- Architecture
- Frontend: Kiro IDE (the only frontend)
- Repository layout
- Prerequisites
- Quick start
- 1. Clone and install deps
- 2. Bootstrap CDK (first time per account/region)
- 3. Deploy
- Account guard
- Stack outputs
- Personas and the handoff state machine
- Configured chain (BA → SA → Developer → QA → DevOps)
- Maintenance Specialist (operations dashboard)
- The Git round-trip (Developer → QA)
- Tear down
- Project structure deep dive
- Tests
- CDK assertion + account-guard tests
- Project API + record store + validators + post-confirm + e2e (Python; requires the venv at cdk/custom-resources/.venv-project-api)
- DynamoDB/S3 are exercised against in-memory fakes (tests/fake_dynamodb.py, tests/fake_s3.py) — NOT moto.
- Kiro frontend MCP server (Python; the only frontend) — includes the platform tools,
- the multi-persona end-to-end scenario, hook-gating, and agent/skill/Power/steering config tests
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The full step-by-step user

### Architecture and design: Architecture

> User interactions flow entirely

### Technology and requirements: Prerequisites

> **AWS account** with administrator

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 435,937 |
| TypeScript | 91,875 |
| Shell | 21,051 |
| PowerShell | 4,350 |
| JavaScript | 159 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, dotenv, prettier, prettier-plugin-sh
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-bedrock-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, fast-check, jest, source-map-support, ts-jest, ts-node, typescript, yaml
- code/kiro-mcp/pyproject.toml (capture: captured) — dependency clues: boto3, mcp, pytest, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-20T21:08:53Z
- Last pushed: 2026-10-20T21:10:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-sdlc-demo2)
- [README](https://github.com/aws-samples/sample-agentic-sdlc-demo2/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-sdlc-demo2/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-sdlc-demo2/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
