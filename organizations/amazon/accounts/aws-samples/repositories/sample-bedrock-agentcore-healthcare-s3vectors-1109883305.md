# aws-samples/sample-bedrock-agentcore-healthcare-s3vectors

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-healthcare-s3vectors](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors/blob/main/README.md)
- README blob SHA: 9e5fd5e3efcebf7cb133b85332c523d521143aec
- README bytes captured: 14186
- README truncated at capture limit: False
- Repository ID: 1109883305
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent healthcare system demonstrating clinical decision support using Amazon Bedrock AgentCore and S3 Vectors for semantic search

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:32:24+00:00

### Short excerpt (up to 300 words)

> This multi-agent healthcare system pip install -r requirements.txt This solution uses Amazon **Required AWS Services:** Amazon **IAM-Based Authentication**: CloudFormation-managed IAM

### README headings

- Healthcare AI Agents with S3 Vectors
- Overview
- Architecture
- Multi-Agent System
- Data Sources
- ACR Guidelines Database
- FHIR Patient Database
- Respiratory Billing Database
- Deployment
- Prerequisites
- Setup
- Clone repository
- Configure AWS credentials (choose one method)
- Option 1: AWS SSO
- Follow prompts to authenticate via SSO portal
- Option 2: Assume IAM Role
- Export temporary credentials from assume-role output
- Verify AWS credentials
- Create virtual environment
- Install dependencies
- Two-Stage Deployment
- Wait for completion
- Fetch billing data from Washington State HCA
- Create S3 Vector indexes
- Generate and ingest FHIR embeddings
- Generate and ingest billing embeddings
- Upload ACR guidelines to S3
- Create Knowledge Base and start ingestion
- Get Knowledge Base ID (from setup_knowledge_base.py output or list available KBs)
- Configure S3 Vector data sources (these should match your created buckets and indexes)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This multi-agent healthcare system

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> This solution uses Amazon

### Technology and requirements: Prerequisites

> **Required AWS Services:** Amazon

### Limitations and security: AgentCore Security

> **IAM-Based Authentication**: CloudFormation-managed IAM

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 91,724 |
| Shell | 7,918 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, fastapi, strands-agents, strands-agents-tools, uvicorn
- streamlit_app/requirements.txt (capture: captured) — dependency clues: PyPDF2, boto3, pandas, python-dotenv, strands-agents, strands-agents-tools, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 6
- Last updated: 2026-09-15T05:10:40Z
- Last pushed: 2026-07-16T09:17:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-healthcare-s3vectors/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
