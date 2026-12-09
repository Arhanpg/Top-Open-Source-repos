# aws-samples/sample-hospitality-insights

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-hospitality-insights](https://github.com/aws-samples/sample-hospitality-insights)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-hospitality-insights/blob/main/README.md)
- README blob SHA: 6d6f460941b47c35c7d88d5637e8ff578ba6b009
- README bytes captured: 21202
- README truncated at capture limit: False
- Repository ID: 1211575018
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:29:15+00:00

### Short excerpt (up to 300 words)

> npm install The application is built AWS Account with permissions **Authentication & Authorization:** Cognito

### README headings

- Hospitality Insights
- Architecture
- Scraper & Analysis Workflow
- Quick Start
- 1. Deploy infrastructure
- 2. Deploy frontend
- Edit .env with your AWS config
- 3. Create admin user
- 4. Access dashboard
- Visit your CloudFront URL and login
- Project Structure
- Prerequisites
- Deployment
- 1. Deploy Infrastructure
- Deploy all stacks (Foundation, Data, Auth, Backend, Frontend, Monitoring)
- Or deploy individually
- 2. Deploy Chatbot Agent (AgentCore)
- Optional: override defaults via environment variables
- export AGENT_NAME=hospitality-insights-chatbot-agent
- export AWS_DEFAULT_REGION=us-east-1
- export BEDROCK_MODEL_ID=us.anthropic.claude-sonnet-4-6
- export AGENTCORE_EXECUTION_ROLE=arn:aws:iam::...:role/...
- 3. Deploy Frontend
- Install dependencies
- Configure environment
- Edit .env with values from CloudFormation outputs:
- - VITE_USER_POOL_ID
- - VITE_USER_POOL_CLIENT_ID
- - VITE_API_ENDPOINT
- - VITE_AWS_REGION

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> npm install

### Architecture and design: Architecture

> The application is built

### Technology and requirements: Prerequisites

> AWS Account with permissions

### Limitations and security: Security

> **Authentication & Authorization:** Cognito

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 602,050 |
| TypeScript | 372,796 |
| CSS | 92,460 |
| Shell | 13,826 |
| JavaScript | 3,848 |
| HTML | 481 |
| Dockerfile | 200 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agentcore/Dockerfile (capture: captured)
- agentcore/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, pydantic, python-dotenv, strands-agents, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-cognito-identity-provider, @dnd-kit/core, @dnd-kit/sortable, @dnd-kit/utilities, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, aws-rum-web, react, react-dom, react-router-dom, recharts, typescript, vite
- cloudformation/tests/requirements.txt (capture: captured) — dependency clues: boto3, pytest, pyyaml
- cloudformation/lambda/actions/requirements.txt (capture: captured)
- cloudformation/lambda/admin/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-06-04T13:12:36Z
- Last pushed: 2026-06-30T07:38:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-hospitality-insights)
- [README](https://github.com/aws-samples/sample-hospitality-insights/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-hospitality-insights/issues)
- [Releases](https://github.com/aws-samples/sample-hospitality-insights/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
