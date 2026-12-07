# aws-samples/sample-agentic-data-classification-and-redaction

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-data-classification-and-redaction](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction/blob/main/README.md)
- README blob SHA: 7a42fd5dac1482c4ec2d84ba2830ff4b19ea9b82
- README bytes captured: 14728
- README truncated at capture limit: False
- Repository ID: 1346139185
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An end-to-end sample showing how to build a conversational AI research assistant that automatically classifies documents for MNPI/PII/security sensitivity and enforces per-user redaction at query time using Amazon Bedrock AgentCore, Guardrails, and OpenSearch Serverless vector search.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:04:11+00:00

### Short excerpt (up to 300 words)

> AWS CLI v2 configured

### README headings

- Agentic Data Classification and Redaction
- Architecture
- Two Pipelines
- Key Services
- Enforcement Model
- Evolving the Classification Rules
- Demo Users
- Prerequisites
- Deployment
- One-Command Deploy
- Step-by-Step (if needed)
- 1. Build and push agent container to ECR (ARM64 required by AgentCore)
- 2. Package Lambda functions and upload to S3
- (deploy.sh handles this automatically — zips each Lambda with deps)
- 3. Deploy base infrastructure (CloudFormation)
- 4. Deploy AgentCore stack (two-phase: without targets, then with targets)
- Then re-deploy with DeployTargets=true
- 5. Configure Runtime env vars (Gateway URL + Memory ID)
- 6. Seed entitlements
- 6b. Seed the classification prompt (Bedrock Prompt Management) + publish ARN to SSM
- 7. Build and deploy frontend
- 8. Upload sample data
- Accessing the Demo
- Demo Scenarios
- Project Structure
- Cleanup
- Or manually:
- 1. Delete AgentCore stack first (depends on base stack outputs)
- 2. Delete base infrastructure stack (includes OpenSearch Serverless collection)
- 3. Delete ECR repository and Lambda code bucket

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,511 |
| TypeScript | 29,816 |
| Shell | 22,446 |
| CSS | 10,937 |
| HTML | 383 |
| Dockerfile | 295 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, mcp-proxy-for-aws, strands-agents, strands-agents-builder
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, typescript, vite
- lambdas/backend-api/requirements.txt (capture: captured) — dependency clues: boto3
- lambdas/classification/requirements.txt (capture: captured) — dependency clues: opensearch-py, requests, requests-aws4auth
- lambdas/data-retrieval-tool/requirements.txt (capture: captured) — dependency clues: requests, requests-aws4auth

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-09-18T14:27:44Z
- Last pushed: 2026-10-21T17:18:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction)
- [README](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-data-classification-and-redaction/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
