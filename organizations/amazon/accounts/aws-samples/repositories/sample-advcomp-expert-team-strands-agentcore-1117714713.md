# aws-samples/sample-advcomp-expert-team-strands-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-advcomp-expert-team-strands-agentcore](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore/blob/main/README.md)
- README blob SHA: fbe189d1ea2965c302adc99a5c5aa0900162e6dd
- README bytes captured: 13080
- README truncated at capture limit: False
- Repository ID: 1117714713
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:29:02+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt cdk deploy --require-approval never **AWS Services Required:** Amazon Response time: 25-60 seconds

### README headings

- Advanced Computing Team Collaboration Swarm
- What This Does
- Architecture
- AWS Infrastructure
- Multi-Agent System
- Prerequisites
- Quick Start
- 1. Environment Setup
- Clone and setup
- Install dependencies
- Configure environment
- Edit .env with your AWS_REGION and credentials
- 2. Deploy Infrastructure
- Deploy all components via CDK (single command)
- 3. Populate Knowledge Bases (Optional)
- Get bucket names from CDK outputs
- Upload documents to S3 buckets
- ... repeat for other domains
- Trigger knowledge base sync (or use web app KB Manager page)
- 4. Run Web Interface
- Configuration
- Model Selection
- Environment Variables
- Project Structure
- Usage Examples
- How It Works
- Expert Selection
- Knowledge Base Access
- Memory System
- Testing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Deploy all components via CDK (single command)

> cdk deploy --require-approval never

### Technology and requirements: Prerequisites

> **AWS Services Required:** Amazon

### Limitations and security: Limitations

> Response time: 25-60 seconds

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 231,105 |
| Dockerfile | 1,231 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, bedrock-agentcore, boto3, cdk-ecr-deployment, cdklabs.generative_ai_cdk_constructs, constructs, python-dotenv, strands-agents, streamlit
- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: PyJWT, aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, fastapi, httpx, pydantic, python-dotenv, requests, strands-agents, strands-agents-tools, uv, uvicorn
- web_app/Dockerfile (capture: captured)
- web_app/requirements.txt (capture: captured) — dependency clues: altair, boto3, pandas, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 0
- Last updated: 2026-04-08T17:18:40Z
- Last pushed: 2026-07-28T10:28:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore)
- [README](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-advcomp-expert-team-strands-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
