# aws-samples/sample-pdf-to-insights-idp-solution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pdf-to-insights-idp-solution](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution/blob/main/README.md)
- README blob SHA: 88e286e09e6a8863eb2b298bfe5692f22ddd4b15
- README bytes captured: 21569
- README truncated at capture limit: False
- Repository ID: 1267890444
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:05:49+00:00

### Short excerpt (up to 300 words)

> This solution implements a ✅ **Automatic Resource Discovery**: pip install -r requirements.txt This solution implements a **AWS CLI** configured with 1. **No hardcoded credentials**:

### README headings

- Bedrock Data Automation (BDA) Pipeline with Strand Agents
- 🚀 **MAJOR UPDATE: Real Data Integration & Production Ready**
- 🏗️ Architecture Overview
- 🚀 Quick Start
- Prerequisites
- ⚠️ Important Security Notes
- 1. Clone and Setup
- Clone the repository
- Set up Python virtual environment
- Install dependencies
- Make scripts executable
- 2. Configure API Keys (Optional - for Real Data)
- Copy environment template
- Edit .env with your API keys
- 3. Deploy Everything (Infrastructure + AgentCore)
- Configure AWS profile (if not already done)
- Deploy with automatic configuration
- The script will:
- - Create .env file automatically from your AWS profile
- - Deploy all CDK stacks
- - Update .env with deployment outputs (Knowledge Base ID, etc.)
- Deploy to Production
- 4. Test Deployed Agents
- Test all agents
- Test with detailed real responses
- Test specific agent
- 5. Start the UI
- The deployment script already configured the UI
- Install dependencies (if not already done)
- Start the Cloudscape UI server

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 🏗️ Architecture Overview

> This solution implements a

### Features and capabilities: Cleanup Features

> ✅ **Automatic Resource Discovery**:

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: 🏗️ Architecture Overview

> This solution implements a

### Technology and requirements: Prerequisites

> **AWS CLI** configured with

### Limitations and security: ⚠️ Important Security Notes

> 1. **No hardcoded credentials**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 613,942 |
| JavaScript | 152,229 |
| Shell | 100,062 |
| CSS | 61,703 |
| HTML | 320 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aiohttp, aws-cdk-lib, aws-lambda-powertools, bedrock-agentcore, boto3, cdk-nag, certifi, chardet, charset-normalizer, constructs, idna, pypdf, requests, requests-aws4auth, strands-agents, urllib3
- bda-cloudscape-ui/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, lucide-react, react, react-dom, react-markdown, recharts, remark-gfm, vite
- lambda_layers/api-deps/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, certifi, requests, urllib3
- lambda_layers/python-deps/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, certifi, chardet, charset-normalizer, idna, pypdf, requests, requests-aws4auth, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-16T18:19:58Z
- Last pushed: 2026-10-08T17:48:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution)
- [README](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution/issues)
- [Releases](https://github.com/aws-samples/sample-pdf-to-insights-idp-solution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
