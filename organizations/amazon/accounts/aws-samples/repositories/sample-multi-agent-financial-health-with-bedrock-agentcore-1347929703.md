# aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 077cc03661ec7f97cd02a742a56982f8662d6a79
- README bytes captured: 22195
- README truncated at capture limit: False
- Repository ID: 1347929703
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent financial health analysis with Amazon Bedrock AgentCore and the Strands Agents SDK. Reads credit card statements, diagnoses financial health, finds recurring expenses, and builds an optimized payment plan. Spanish UI, for Latin American credit markets.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T19:00:28+00:00

### Short excerpt (up to 300 words)

> The system uses the AWS CLI v2, configured

### README headings

- Multi-agent financial health analysis with Amazon Bedrock AgentCore
- Prerequisites
- Deployment
- 1. Create the infrastructure
- 2. Create a user
- 3. Open the application
- Fast iteration
- How to use the application
- 1. Configure your profile
- 2. Upload the statements
- 3. Wait for the analysis
- 4. Read the results
- 5. Simulate a scenario
- 6. Track your progress
- Architecture
- Agent collaboration
- AWS services
- Technical decisions
- Responsible AI
- Project structure
- Environment variables
- Backend, through SSM Parameter Store
- Frontend, in `.env`
- Test PDF files
- Tests
- Unit tests
- End-to-end test
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The system uses the

### Technology and requirements: Prerequisites

> AWS CLI v2, configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 244,054 |
| TypeScript | 90,678 |
| CSS | 28,814 |
| Shell | 22,535 |
| JavaScript | 616 |
| HTML | 357 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pyproject.toml (capture: captured) — dependency clues: anthropic, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, flask, flask-cors, pyarrow, pydantic, python-dotenv, pyyaml, strands-agents
- backend/requirements.txt (capture: captured) — dependency clues: anthropic, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, flask, flask-cors, pyarrow, pydantic, python-dotenv, pyyaml, strands-agents
- demo/requirements.txt (capture: captured) — dependency clues: reportlab
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @eslint/js, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-markdown, recharts, remark-breaks, remark-gfm, typescript, typescript-eslint, vite
- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- backend/lambda/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-09-11T21:07:29Z
- Last pushed: 2026-10-24T02:06:09Z
- Topics: agents-as-tools, amazon-bedrock, aws-cdk, bedrock-agentcore, generative-ai, multi-agent, personal-finance, serverless, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-financial-health-with-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
