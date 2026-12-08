# aws-samples/sample-amazon-bedrock-property-inspection-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-bedrock-property-inspection-agent](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent/blob/main/README.md)
- README blob SHA: 51e9d422745f9855d169d25aa166b61879823e7a
- README bytes captured: 21400
- README truncated at capture limit: False
- Repository ID: 1190025057
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI powered sample and solution for detecting anomalies in real estate and construction property images, with a conversational AI agent for deeper follow-up analysis. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:44:41+00:00

### Short excerpt (up to 300 words)

> This solution combines two **AI-Powered Image Analysis** — The PNGs in docs/ AWS CLI configured (aws Before using this solution

### README headings

- Construction & Real Estate Property Quality Assurance(QA) Solution
- 1. Solution Overview
- 2. Key Features
- 3. Architecture
- Image Analysis Flow
- Agentic AI Chat Flow
- 4. Project Structure
- 5. Deploy to an AWS Account
- Prerequisites
- Step 1 — Deploy Cognito (authentication)
- Step 2 — Deploy the backend (Lambda, S3, DynamoDB, HTTP API, IAM roles)
- Step 3 — Create AgentCore Memory (one-time setup)
- Step 4 — Build and deploy the agent container
- Step 5 — Configure the frontend
- Step 6 — Deploy the frontend (CloudFront + S3)
- Step 7 — Verify
- Changing the Bedrock model
- 6. Security Considerations
- Test in lower environments first
- Do not use production data
- Productionising requires security hardening
- 7. Regenerating Architecture Diagrams(reference)
- 8. Tear Down
- Empty S3 buckets
- Delete ECR repository
- Delete CloudFormation stacks
- List and delete AgentCore Runtime
- List and delete AgentCore Memory
- 9. Troubleshooting Tips
- "SignUp is not permitted for this user pool"

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1. Solution Overview

> This solution combines two

### Features and capabilities: 2. Key Features

> **AI-Powered Image Analysis** —

### Architecture and design: 7. Regenerating Architecture Diagrams(reference)

> The PNGs in docs/

### Technology and requirements: Prerequisites

> AWS CLI configured (aws

### Limitations and security: Productionising requires security hardening

> Before using this solution

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 40,363 |
| Python | 35,859 |
| CSS | 23,259 |
| HTML | 20,124 |
| Shell | 6,646 |
| Dockerfile | 527 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- backend/requirements.txt (capture: captured) — dependency clues: boto3, cfnresponse

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-07-22T13:41:56Z
- Last pushed: 2026-03-24T14:39:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent)
- [README](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-bedrock-property-inspection-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
