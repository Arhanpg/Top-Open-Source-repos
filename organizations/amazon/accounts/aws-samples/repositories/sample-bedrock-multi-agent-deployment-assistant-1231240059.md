# aws-samples/sample-bedrock-multi-agent-deployment-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-multi-agent-deployment-assistant](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant/blob/main/README.md)
- README blob SHA: b32b938a8f3ca2bd287d95d728b839eeaa013313
- README bytes captured: 9871
- README truncated at capture limit: False
- Repository ID: 1231240059
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A generalized, AI-powered product deployment assistant. Uses a multi-agent pipeline (Strands + Amazon Bedrock) to guide users through deploying any product catalog on AWS: gathering requirements via interview, generating architecture designs, producing Infrastructure-as-Code (CloudFormation), and creating documentation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:50:00+00:00

### Short excerpt (up to 300 words)

> cd backend && uv Browser → Next.js Frontend cd backend && uv This repository is a

### README headings

- AI Deploy Assistant
- Quick Start
- Install dependencies
- Configure environment
- Edit backend/.env — set AI_DEPLOY_AWS_REGION to your Bedrock-enabled region
- Start both services
- Architecture
- Core Concepts
- Two Config Files
- 4-Stage Pipeline
- Knowledge Base Provider
- Project Structure
- Configuration Reference
- Environment Variables
- Development
- Run backend only
- Run tests
- Run frontend
- Local Knowledge Base
- Security & Known Posture Items
- Known deferred refactors
- Suppressed cdk-nag findings (with rationale at the suppression site)
- Other posture notes
- Deployment
- Authors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> cd backend && uv

### Architecture and design: Architecture

> Browser → Next.js Frontend

### Technology and requirements: Install dependencies

> cd backend && uv

### Limitations and security: Security & Known Posture Items

> This repository is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 865,018 |
| TypeScript | 338,856 |
| Shell | 26,964 |
| Dockerfile | 2,501 |
| JavaScript | 2,498 |
| CSS | 467 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, cfn-lint, checkov, fastapi, pydantic, pydantic-settings, pyjwt, python-dotenv, pyyaml, slowapi, strands-agents, strands-agents-tools, tenacity, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @tailwindcss/postcss, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @vitejs/plugin-react, dompurify, eslint, eslint-config-next, jsdom, mermaid, next, react, react-dom, react-markdown, react-syntax-highlighter, remark-gfm, tailwindcss
- infra/package.json (capture: captured) — dependency clues: @types/node, @vitest/coverage-v8, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript, vitest
- backend/tools/validate-mermaid/package.json (capture: captured) — dependency clues: mermaid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-11-01T22:07:31Z
- Last pushed: 2026-09-01T22:22:45Z
- Topics: bedrock, deployment-assistant, multi-agent

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant)
- [README](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-multi-agent-deployment-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
