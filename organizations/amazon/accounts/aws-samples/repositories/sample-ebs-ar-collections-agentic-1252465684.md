# aws-samples/sample-ebs-ar-collections-agentic

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ebs-ar-collections-agentic](https://github.com/aws-samples/sample-ebs-ar-collections-agentic)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ebs-ar-collections-agentic/blob/main/README.md)
- README blob SHA: 15820f8eca0f8d692c11c609c7b51ae6e8c5b8a8
- README bytes captured: 16316
- README truncated at capture limit: False
- Repository ID: 1252465684
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:43:13+00:00

### Short excerpt (up to 300 words)

> A conversational AI agent AWS account with Amazon

### README headings

- Oracle EBS Cash Flow Analytics Platform
- What It Does
- Architecture
- Prerequisites
- Deployment
- Step 1: Configure
- Edit deploy-config.json with your account-specific values
- Step 2: Deploy Oracle EBS PL/SQL Packages and REST Services
- 1. Download Patch 13602850 (p13602850_R12_GENERIC.zip) from My Oracle Support
- to a temp directory on the app server, e.g. /tmp/p13602850/
- 2. Source the EBS environment
- 3. Run the Oracle-provided setup script
- When prompted, provide the path: /tmp/p13602850
- Step 3: Deploy Everything
- Step 4: Create Amazon Redshift Views (after Zero ETL replication)
- Teardown
- Step 5: Create Amazon Cognito User
- Get the User Pool ID from stack outputs (printed by deploy.sh)
- Step 6: Verify
- Data Pipeline Patterns
- Zero ETL (Primary)
- Zero ETL Data Filter Syntax (Critical)
- Collections Actions
- Credit Hold Profile Resolution
- Analytical Views
- Project Structure
- Configuration Flow
- How the Agent Works
- Documentation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> A conversational AI agent

### Technology and requirements: Prerequisites

> AWS account with Amazon

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 104,865 |
| Shell | 66,716 |
| JavaScript | 13,824 |
| CSS | 11,237 |
| HTML | 452 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agentcore_version/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, requests, strands-agents, strands-agents-tools
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, aws-amplify, react, react-dom, react-markdown, react-scripts, remark-gfm
- collections_agent/lambda/requirements.txt (capture: captured) — dependency clues: charset-normalizer, requests
- frontend/lambda/requirements.txt (capture: captured) — dependency clues: python-jose

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-09-09T21:55:57Z
- Last pushed: 2026-09-09T21:55:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ebs-ar-collections-agentic)
- [README](https://github.com/aws-samples/sample-ebs-ar-collections-agentic/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ebs-ar-collections-agentic/issues)
- [Releases](https://github.com/aws-samples/sample-ebs-ar-collections-agentic/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
