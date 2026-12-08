# aws-samples/sample-bedrock-agentcore-gateway-user-federation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-gateway-user-federation](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation/blob/main/README.md)
- README blob SHA: 746e9967b3ccf30077fb6abd958d162ebd8e329d
- README bytes captured: 9137
- README truncated at capture limit: False
- Repository ID: 1140926197
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Expose OAuth 2.0-secured APIs as MCP tools for AI agents while preserving user authentication context using Amazon Bedrock AgentCore Gateway Interceptors

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:31:36+00:00

### Short excerpt (up to 300 words)

> **USER_FEDERATION pattern** - JWT npm install flowchart LR User([User]) --> Node.js 18+ Python 3.10+ Okta SSO with Authorization

### README headings

- Amazon Bedrock AgentCore Gateway User Federation
- Key Features
- Quick Start
- 1. Clone repository
- 2. Configure environment (see docs/SETUP.md)
- 3. Start services (3 terminals)
- Terminal 1 - Frontend
- Terminal 2 - Backend
- Terminal 3 - API
- Project Structure
- Architecture
- Features
- Authentication & Security
- User Experience
- AI Capabilities
- POC Features
- Documentation
- Component Documentation
- Technology Stack
- Development
- Prerequisites
- Local Development
- Frontend (http://localhost:3000)
- Backend (http://localhost:5002)
- API (http://localhost:5001)
- Deployment
- AWS Deployment
- Install dependencies
- Bootstrap CDK (first time only)
- Deploy all stacks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **USER_FEDERATION pattern** - JWT

### Getting started and usage: Install dependencies

> npm install

### Architecture and design: Architecture

> flowchart LR User([User]) -->

### Technology and requirements: Prerequisites

> Node.js 18+ Python 3.10+

### Limitations and security: Authentication & Security

> Okta SSO with Authorization

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 95,029 |
| TypeScript | 53,465 |
| JavaScript | 24,427 |
| CSS | 13,003 |
| Shell | 9,921 |
| Dockerfile | 1,733 |
| HTML | 445 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- api/requirements.txt (capture: captured) — dependency clues: flask, flask-cors, python-dotenv
- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: flask, flask-cors, python-dotenv, requests
- frontend/package.json (capture: captured) — dependency clues: @okta/okta-auth-js, @okta/okta-react, axios, react, react-dom, react-markdown, react-router-dom, react-scripts
- base-infra/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apprunner-alpha, @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- agentcore/agents/userassistant/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-08-18T10:21:55Z
- Last pushed: 2026-04-21T18:29:40Z
- Topics: agentcore, ai-agents, amazon-bedrock, aws, aws-cdk, jwt, mcp, oauth2, python, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-gateway-user-federation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
