# aws-samples/sample-mcp-deployment-patterns

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-deployment-patterns](https://github.com/aws-samples/sample-mcp-deployment-patterns)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-deployment-patterns/blob/main/README.md)
- README blob SHA: 631361a26c5feb56deb9073b22b4864e33b66fb1
- README bytes captured: 18094
- README truncated at capture limit: False
- Repository ID: 1113454342
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:12:52+00:00

### Short excerpt (up to 300 words)

> This project demonstrates different pip install mcp httpx npm install -g @modelcontextprotocol/inspector

### README headings

- MCP Deployment Patterns on AWS using a sample maths MCP Server
- Table of Contents
- Overview
- Project Structure
- Configuration Management
- Setting Up Configuration
- For AgentCore with SigV4/IAM
- Create .env with your configuration
- For AgentCore with OAuth
- Create .env with your configuration
- For Serverless
- Create .env with your configuration
- Deployment Methods
- 1. Amazon Bedrock AgentCore with IAM Sigv4Authentication
- AgentCore Configuration
- Amazon Cognito Configuration (optional, for token generation)
- 2. Amazon Bedrock AgentCore with OAuth/Cognito Authentication
- AgentCore Configuration
- OAuth Configuration
- Amazon Cognito Configuration
- 3. Serverless (AWS Lambda + Amazon API Gateway)
- Deployment Configuration
- Amazon Cognito User Credentials for Testing
- Amazon Cognito Configuration (from AWS CloudFormation outputs)
- 4. Amazon ECS Container Deployment
- Amazon ECS Configuration
- Container Configuration
- Load Balancer Configuration
- Run the browser-based OAuth flow through API Gateway.
- 5. Amazon EKS Kubernetes Deployment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates different

### Getting started and usage: Install dependencies

> pip install mcp httpx

### Technology and requirements: Prerequisites

> npm install -g @modelcontextprotocol/inspector

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 98,359 |
| Shell | 45,200 |
| Dockerfile | 3,060 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: mcp
- deploy-agentcore-iam/Dockerfile (capture: captured)
- deploy-agentcore-oauth/Dockerfile (capture: captured)
- deploy-ecs/Dockerfile (capture: captured)
- deploy-eks/Dockerfile (capture: captured)
- deploy-agentcore-iam/src/requirements.txt (capture: captured) — dependency clues: boto3, fastmcp, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-11-30T01:11:51Z
- Last pushed: 2026-11-12T11:13:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-deployment-patterns)
- [README](https://github.com/aws-samples/sample-mcp-deployment-patterns/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-deployment-patterns/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-deployment-patterns/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
