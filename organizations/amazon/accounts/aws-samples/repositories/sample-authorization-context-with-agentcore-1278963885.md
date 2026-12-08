# aws-samples/sample-authorization-context-with-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-authorization-context-with-agentcore](https://github.com/aws-samples/sample-authorization-context-with-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-authorization-context-with-agentcore/blob/main/README.md)
- README blob SHA: 6c56c1eef7dea52d1e9e0472626d3beb6a6b3787
- README bytes captured: 10627
- README truncated at capture limit: False
- Repository ID: 1278963885
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:57:11+00:00

### Short excerpt (up to 300 words)

> Python 3.11+ Docker or

### README headings

- Propagation of User Context in Agentic Applications Using Amazon Bedrock AgentCore
- Architecture
- Data Flow
- Prerequisites
- How It Works
- Inbound Authorization (All Patterns)
- Pattern 1: DynamoDB (Zero-Trust Per-Request Credentials)
- Pattern 2: Knowledge Base / S3 (Execution Role ABAC)
- Pattern 3: Salesforce (AgentCore Identity On-Behalf-Of Token Exchange)
- Project Structure
- Setup
- 1. Deploy Infrastructure
- 2. Configure Environment
- 3. Create Knowledge Base
- 4. Seed Demo Data
- 5. Create Test Users
- 6. Deploy Agents to AgentCore Runtime
- 7. Run the App
- Cleanup
- Delete agents (via deploy_agent.py --delete or AWS Console)
- Delete ECR repository
- Delete CloudFormation stack
- Delete Knowledge Base (via AWS Console or CLI)
- Delete Cognito users (via AWS Console or CLI)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Python 3.11+ Docker or

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 73,581 |
| Dockerfile | 588 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, python-dotenv, requests, streamlit
- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, fastapi, pydantic, requests, strands-agents, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-10-20T15:58:34Z
- Last pushed: 2026-08-21T18:20:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-authorization-context-with-agentcore)
- [README](https://github.com/aws-samples/sample-authorization-context-with-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-authorization-context-with-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-authorization-context-with-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
