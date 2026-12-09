# aws-samples/sample-logistics-agent-agentcore-runtime

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-logistics-agent-agentcore-runtime](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime/blob/main/README.md)
- README blob SHA: 4a2bc4d55b6fadd47538b7d5f23ed0ab77ebbfc4
- README bytes captured: 16229
- README truncated at capture limit: False
- Repository ID: 1118494704
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates building a logistics tracking agent using Strands Agents SDK and an OpenAI model hosted on Amazon Bedrock AgentCore Runtime with VPC connectivity. The implementation shows how to create an intelligent agent that uses local tools to query a private Amazon RDS database running in an Amazon VPC to track shipments and delays.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:59:39+00:00

### Short excerpt (up to 300 words)

> This project is deployed pip install -r agent/requirements.txt **AWS Requirements:** AWS Account See CONTRIBUTING for more

### README headings

- Deploy an agent with VPC Connectivity using Amazon Bedrock AgentCore Runtime
- Deployment Overview
- Prerequisites
- Architecture Overview
- Phase 1: Initial Setup and Infrastructure Deployment
- Step 1.1: Clone Repository and Setup Python Environment
- Clone the repository (if not already done)
- Create and activate virtual environment at the root level
- Install agent dependencies
- Navigate to CDK directory and install CDK dependencies
- Step 1.2: Start Docker
- Step 1.3: Create OpenAI API Key Secret
- Create the secret and capture the ARN
- Export for later use
- Step 1.4: Deploy RDS VPC Stack
- Wait for completion (takes ~10-15 minutes due to RDS creation)
- Step 1.5: Verify Stack Outputs
- Phase 2: Setup Database Schema and Seed Data
- Step 2.1: Deploy Helper Instance Stack
- Wait for completion (takes ~5-7 minutes)
- Step 2.2: Get Helper Instance Details
- Get instance ID and bucket name
- Step 2.3: Upload SQL Files to S3
- Upload schema and seed data
- Verify upload
- Step 2.4: Connect to Helper Instance
- Step 2.5: Setup Database
- Install PostgreSQL client and tools
- Download SQL files from S3
- Get database credentials

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Deployment Overview

> This project is deployed

### Getting started and usage: Install agent dependencies

> pip install -r agent/requirements.txt

### Technology and requirements: Prerequisites

> **AWS Requirements:** AWS Account

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,790 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-mocked-tools/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, strands-agents, strands-agents-tools
- agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, pg8000, strands-agents, strands-agents-tools
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 28
- Forks at capture: 14
- Last updated: 2026-10-09T15:18:52Z
- Last pushed: 2026-07-28T08:09:38Z
- Topics: agentic-ai, aws, bedrock-agentcore, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime)
- [README](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime/issues)
- [Releases](https://github.com/aws-samples/sample-logistics-agent-agentcore-runtime/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
