# aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 545d8b21218da62e710d2cdb1ddb9c5318402c0d
- README bytes captured: 27183
- README truncated at capture limit: False
- Repository ID: 1287203485
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:11:23+00:00

### Short excerpt (up to 300 words)

> Browser (you) │ ▼ **Multi-page UI** — dedicated npm install ./init-sample-app.sh ./init-local-runtime.sh The platform is one This is sample code,

### README headings

- Agentic Distributed Testing with Bedrock AgentCore
- Screenshots
- The Problem
- Agentic Testing
- Repository Structure
- Architecture
- Overview
- Local runtime
- AgentCore runtime
- How chrome-devtools-mcp and AgentCore Browser connect
- In both modes
- User Interface
- Deployment
- Setup
- Copy the example env and adjust as needed
- Install once (root workspace covers both backend/ and frontend/ — see /package.json)
- In your own terminal — running this directly (not backgrounded by a
- script) means your editor's port auto-forwarding (e.g. VS Code, which
- watches a terminal's own output) picks up both ports correctly:
- Or run them separately in their own terminals: npm run dev:backend / npm run dev:frontend
- Target URL already defaults to the sample app at http://localhost:8020,
- so no Settings change needed.
- Stop the Docker pieces when you're done (an AgentCore Runtime in AWS keeps
- running — see Cleaning Up below); stop the platform yourself (Ctrl-C):
- Cleaning Up
- Environment Variables
- Features
- Sample App
- Frontend: http://localhost:8020
- Backend API: http://localhost:8021

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Browser (you) │ ▼

### Features and capabilities: Features

> **Multi-page UI** — dedicated

### Getting started and usage: Install once (root workspace covers both backend/ and frontend/ — see /package.json)

> npm install ./init-sample-app.sh ./init-local-runtime.sh

### Architecture and design: Architecture

> The platform is one

### Limitations and security: Security & Compliance

> This is sample code,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 524,541 |
| Java | 107,525 |
| CSS | 82,720 |
| TypeScript | 21,791 |
| Shell | 16,870 |
| Dockerfile | 4,808 |
| HTML | 738 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: concurrently
- agent-runtime-local/Dockerfile (capture: captured)
- agent-runtime-local/package.json (capture: captured) — dependency clues: express, ws
- backend/Dockerfile (capture: captured)
- backend/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, aws-jwt-verify, bedrock-agentcore, better-sqlite3, cors, dotenv, express, js-yaml, ws
- frontend/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-10-14T14:03:58Z
- Last pushed: 2026-12-04T21:39:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-distributed-testing-with-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
