# aws-samples/sample-fgac-agentcore-data-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fgac-agentcore-data-agent](https://github.com/aws-samples/sample-fgac-agentcore-data-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fgac-agentcore-data-agent/blob/main/README.md)
- README blob SHA: 43a54559562913e5b325c1c1b8948ee8d726b213
- README bytes captured: 15518
- README truncated at capture limit: False
- Repository ID: 1374818497
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:10:27+00:00

### Short excerpt (up to 300 words)

> User → Cognito Auth cd ../.. cd frontend/data-chatbot User → Cognito Auth cd ../.. cd frontend/data-chatbot **Principle of least privilege**:

### README headings

- Fine-Grained Access Control (FGAC) Data Agent
- Architecture Overview
- Flow Summary
- Lake Formation Access
- Pre-requisites
- Deploy Backend and Frontend
- Manual Preparation Before Deployment
- 1. Register CDK CloudFormation Execution Role as Lake Formation Administrator
- 2. Download Seed Data
- 3. Log in to ECR Before Deploying
- 4. Set Cognito User Passwords
- Deploying the Solutions
- 1. Deploy the backend CDK stack
- 2. Install dependencies and start frontend
- Download backend configurations that powers the frontend
- Frontend should start at http://localhost:3000
- Scenarios Walkthrough
- 1. View TeamAUser Current Data Access
- 1.1 Log on TeamA User
- 1.2 View What Tables Available to Team A User
- 1.3 Query the sales_extended Table and Count the Number of Rows Grouped by Team
- 1.4. Sign out Team A User
- 2. View TeamBUser Current Data Access
- 2.1 Log on TeamB User
- 2.2 View What Tables Available to Team B User
- 2.3 Query the sales_extended Table and Count the Number of Rows Grouped by Team
- 2.4. Sign out Team B User
- 3. Grant Extra Access to Team A User
- Grant `ASSOCIATE` Permission on IAM Identity for LF Tag Management
- Grant Team A with Category Table

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> User → Cognito Auth

### Getting started and usage: 2. Install dependencies and start frontend

> cd ../.. cd frontend/data-chatbot

### Architecture and design: Architecture Overview

> User → Cognito Auth

### Technology and requirements: 2. Install dependencies and start frontend

> cd ../.. cd frontend/data-chatbot

### Limitations and security: Security Considerations

> **Principle of least privilege**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 207,080 |
| Python | 67,299 |
| CSS | 10,647 |
| Shell | 3,786 |
| Dockerfile | 273 |
| JavaScript | 148 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: boto3, botocore, ipykernel, pandas
- backend/fgacdataagent/Dockerfile (capture: captured)
- backend/fgacdataagent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, pytest, pytest-asyncio, python-dotenv, strands-agents, strands-agents-tools
- backend/fgacdataagent/requirements.txt (capture: captured) — dependency clues: aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, asgiref, async-timeout, attrs, aws-opentelemetry-distro, aws-requests-auth, awscrt, backports-asyncio-runner, beautifulsoup4, bedrock-agentcore, boto3, botocore, certifi, cffi, charset-normalizer, click
- backend/infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, constructs
- frontend/data-chatbot/package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @aws-amplify/ui-react, @aws-sdk/client-lambda, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, aws-amplify, aws-cdk, aws-cdk-lib, constructs, esbuild, fast-check, jest, jest-environment-jsdom, next

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-04T01:20:46Z
- Last pushed: 2026-12-04T00:33:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fgac-agentcore-data-agent)
- [README](https://github.com/aws-samples/sample-fgac-agentcore-data-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fgac-agentcore-data-agent/issues)
- [Releases](https://github.com/aws-samples/sample-fgac-agentcore-data-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
