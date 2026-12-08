# aws-samples/sample-bedrock-activity-dashboard

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-activity-dashboard](https://github.com/aws-samples/sample-bedrock-activity-dashboard)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-activity-dashboard/blob/main/README.md)
- README blob SHA: 64e935046138c95f51be7b0e0e59341f3dd5da6c
- README bytes captured: 108304
- README truncated at capture limit: False
- Repository ID: 1438779813
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A monitoring and governance dashboard for Amazon Bedrock usage. Tracks token consumption, model usage, and cost; runs 13 agents on Bedrock AgentCore Runtime for security, compliance, cost optimization, and usage intelligence.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:27:36+00:00

### Short excerpt (up to 300 words)

> **Analytics Dashboard** — Overview, Node 18 or 20 **Frontend**: React + TypeScript, The deploy scripts prompt Controls enforced in code

### README headings

- Bedrock Activity Dashboard
- Features
- Architecture
- Project Structure
- Prompt History & Encryption
- Where the state lives
- How the toggle gates visibility (every record source)
- How encryption at rest works
- Gatekeeper: enabling the toggle requires a usable key
- Behavior matrix
- Disclaimer
- AI Agents (13)
- Deployment
- Prerequisites at a glance
- Caveat — deploying to a shared AWS account with other API Gateway apps
- Preflight checks (automatic)
- Step 1 — Install Node.js
- Check your glibc version
- Install Node 20 from unofficial-builds
- Persist to PATH
- Step 2 — Install other tooling
- Linux x86_64
- Step 3 — Configure AWS credentials
- or
- Step 4 — Clone the repo
- Step 5 — Deploy the backend (fresh account, end-to-end)
- Step 6 — Deploy the frontend (and bootstrap admin sign-in)
- How the temporary password is delivered
- Step 7 — (Optional) Deploy AgentCore agents
- Re-deploying an existing environment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Analytics Dashboard** — Overview,

### Getting started and usage: Step 1 — Install Node.js

> Node 18 or 20

### Architecture and design: Architecture

> **Frontend**: React + TypeScript,

### Technology and requirements: Prerequisites at a glance

> The deploy scripts prompt

### Limitations and security: Security

> Controls enforced in code

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,696,656 |
| TypeScript | 792,830 |
| Shell | 129,993 |
| JavaScript | 1,184 |
| CSS | 933 |
| Dockerfile | 821 |
| Mako | 635 |
| HTML | 313 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- backend/Dockerfile (capture: captured)
- backend/pyproject.toml (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, alembic, boto3, cryptography, fastapi, fpdf2, httpx, hypothesis, pdfplumber, psycopg2-binary, pydantic, pydantic-settings, pytest, pytest-asyncio, python-docx, python-dotenv, python-multipart, sqlalchemy, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, fast-check, globals, jsdom, react, react-dom, react-markdown, recharts, remark-gfm, typescript
- infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk-lib, constructs, source-map-support, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-30T14:34:59Z
- Last pushed: 2026-11-11T22:46:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-activity-dashboard)
- [README](https://github.com/aws-samples/sample-bedrock-activity-dashboard/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-activity-dashboard/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-activity-dashboard/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
