# aws-samples/sample-mlops-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mlops-agent](https://github.com/aws-samples/sample-mlops-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mlops-agent/blob/main/README.md)
- README blob SHA: a6011fe7617c0a2773bad346e9bfbf3fb2427d4c
- README bytes captured: 33334
- README truncated at capture limit: False
- Repository ID: 1329179170
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:39:40+00:00

### Short excerpt (up to 300 words)

> React Dashboard (CloudFront + AWS CLI configured Node.js Triaged findings are suppressed

### README headings

- Sample MLOps Agent
- Architecture
- Async Resume Pattern
- Project Structure
- CDK Stacks
- Deploy
- Prerequisites
- Optional: seed secrets at deploy time
- cdk/.env  (gitignored — never commit this file)
- Bootstrap and deploy
- Bootstrap (once per account/region)
- Deploy all stacks
- Post-deploy: update secrets (if not set at deploy time)
- Development
- Run Python tests
- Run frontend dev server
- Lint
- Security scanners
- CI
- Observability & Evaluations
- OTEL Pipeline
- Notebook 1: Observability (`1_sample-mlops-agent-observability.ipynb`)
- Notebook 2: Evaluations (`2_sample-mlops-agent-evaluations.ipynb`)
- Online vs On-Demand Evaluation
- Environment Variables (AgentCore container)
- CDK Deploy-Time Environment Variables
- Cost Estimate
- Sample Monthly Cost (us-east-1, 50 Users)
- License
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> React Dashboard (CloudFront +

### Technology and requirements: Prerequisites

> AWS CLI configured Node.js

### Limitations and security: Security scanners

> Triaged findings are suppressed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 637,658 |
| TypeScript | 312,552 |
| Jupyter Notebook | 43,152 |
| JavaScript | 8,702 |
| Dockerfile | 7,786 |
| Shell | 4,649 |
| CSS | 2,143 |
| HTML | 653 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, claude-agent-sdk, openinference-instrumentation-bedrock, openinference-semantic-conventions, opentelemetry-api, opentelemetry-sdk, otel-instrumentation-claude-agent-sdk, pydantic, pytest, pytest-asyncio, requests, ruff
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk-lib, constructs, dotenv, jest, source-map-support, ts-jest, typescript
- frontend/package.json (capture: captured) — dependency clues: @ag-ui/client, @ag-ui/core, @aws-crypto/sha256-browser, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-sagemaker, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @cloudscape-design/components, @cloudscape-design/global-styles, @smithy/signature-v4, @tanstack/react-query, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin
- lambda/callback/Dockerfile (capture: captured)
- lambda/callback/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-02T14:41:51Z
- Last pushed: 2026-11-07T02:16:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mlops-agent)
- [README](https://github.com/aws-samples/sample-mlops-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mlops-agent/issues)
- [Releases](https://github.com/aws-samples/sample-mlops-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
