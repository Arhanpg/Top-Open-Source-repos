# aws-samples/sample-agentcore-debugger

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-debugger](https://github.com/aws-samples/sample-agentcore-debugger)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-debugger/blob/main/README.md)
- README blob SHA: 6300b020f71e2ff2263a54685fa87a45a3446695
- README bytes captured: 12394
- README truncated at capture limit: False
- Repository ID: 1291775548
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI-powered debugger for Amazon Bedrock AgentCore agents - detects, analyzes, and auto-fixes runtime errors, deploys the fix as a draft on AgentCore Runtime to test, and promotes to production on approval.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:01:34+00:00

### Short excerpt (up to 300 words)

> Give it your AgentCore ┌──────────────────────────────────┐ │ CloudFront (WAF) **Authentication**: Cognito JWT tokens

### README headings

- AgentCore Debugger Assistant 🤖🔧
- 🎯 What It Does
- 🧪 Try it with the bundled Sample Agent
- Architecture
- 👥 User Roles & Permissions
- 🔐 Security
- 🛠️ Quick Start
- Local Development
- 1. Clone and configure
- Adjust .env as needed (AUTH_ENABLED defaults to false for local dev)
- 2. Start backend
- 3. Start frontend (separate terminal)
- 4. Access
- Frontend: http://localhost:5173
- Backend API: http://localhost:8000
- API Docs: http://localhost:8000/docs
- AWS Deployment (via GitLab Pipeline)
- Post-Deployment Setup (one time)
- 1. Create the user (email = username)
- 2. Set a permanent password (no forced reset)
- 3. Add to the admin group (groups: admin / operator / viewer are created by the stack)
- Local Development Deployment (alternative)
- Then deploy the frontend
- Project Structure
- 🔧 Tech Stack
- 💰 Cost Estimation (AWS)
- 📖 Documentation
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: 🎯 What It Does

> Give it your AgentCore

### Architecture and design: Architecture

> ┌──────────────────────────────────┐ │ CloudFront (WAF)

### Limitations and security: 🔐 Security

> **Authentication**: Cognito JWT tokens

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 757,467 |
| TypeScript | 343,416 |
| Shell | 9,792 |
| CSS | 1,760 |
| Dockerfile | 1,717 |
| JavaScript | 616 |
| HTML | 357 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, PyYAML, anyio, bedrock-agentcore-starter-toolkit, boto3, botocore, cryptography, duckduckgo-search, fastapi, gunicorn, httpx, idna, pydantic, pydantic-settings, python-dotenv, python-multipart, requests, starlette, strands-agents, uvicorn
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- frontend/package.json (capture: captured) — dependency clues: @emotion/react, @emotion/styled, @eslint/js, @mui/icons-material, @mui/material, @tanstack/react-query, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-markdown, react-router-dom, recharts
- sample_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, jsonschema, numpy, pandas, pydantic, python-dotenv, pyyaml, requests, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-10-25T18:15:39Z
- Last pushed: 2026-10-23T18:03:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-debugger)
- [README](https://github.com/aws-samples/sample-agentcore-debugger/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-debugger/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-debugger/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
