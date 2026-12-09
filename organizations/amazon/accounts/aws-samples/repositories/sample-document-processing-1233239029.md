# aws-samples/sample-document-processing

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-document-processing](https://github.com/aws-samples/sample-document-processing)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-document-processing/blob/main/README.md)
- README blob SHA: 4c871f2bbe8c784bed60adddcfe1d6c7c1ac093b
- README bytes captured: 15059
- README truncated at capture limit: False
- Repository ID: 1233239029
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI-powered document processing platform that extracts structured data from PDF documents using Amazon Bedrock and Strands multi-agent orchestration deployed on AgentCore and model routing with LiteLLM Gateway. Upload a PDF, and the platform automatically chunks, extracts, maps, and validates data into a target JSON schema.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:27:13+00:00

### Short excerpt (up to 300 words)

> **CloudWatch Logs** — Log The platform is organized AWS account with Bedrock See CONTRIBUTING for more

### README headings

- Document Processing Platform
- Demo
- Architecture
- Project Structure
- Prerequisites
- Configuration
- How it works
- Step 1: Root environment
- Step 2: VPC and networking
- Step 3: Backend APIs
- Step 4: LLM Gateway
- Accessing the LiteLLM Dashboard
- From CDK output
- Step 5: Supervisor agent
- Step 6: Workflow orchestration
- Step 7: UI
- Accessing the UI
- Configuration reference files
- Deployment Order
- How It Works
- Documentation
- Cost Estimate (Dev Environment)
- Cleanup
- Cleanup Order
- Quick cleanup (all stacks)
- 1. UI
- 2. Workflow
- 3. AgentCore agent (manual — no CDK stack)
- Delete via the AgentCore console or CLI:
- aws bedrock-agentcore delete-agent-runtime --agent-runtime-id <AGENT_ID>

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is NOT automatically deleted

> **CloudWatch Logs** — Log

### Architecture and design: Architecture

> The platform is organized

### Technology and requirements: Prerequisites

> AWS account with Bedrock

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 118,409 |
| Python | 89,970 |
| Shell | 25,721 |
| JavaScript | 6,568 |
| Dockerfile | 1,376 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- llm-gateway/Dockerfile (capture: captured)
- ui/package.json (capture: captured) — dependency clues: @emotion/react, @emotion/styled, @mui/icons-material, @mui/material, @mui/material-nextjs, @types/node, @types/react, @types/react-dom, @types/uuid, next, react, react-dom, typescript, uuid
- agents/supervisor/Dockerfile (capture: captured)
- agents/supervisor/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, jsonschema, openai, pydantic, pypdf, python-dotenv, strands-agents
- backend/infra/package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- llm-gateway/infra/package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-05-16T10:20:47Z
- Last pushed: 2026-07-27T12:49:36Z
- Topics: agentcore, litellm, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-document-processing)
- [README](https://github.com/aws-samples/sample-document-processing/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-document-processing/issues)
- [Releases](https://github.com/aws-samples/sample-document-processing/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
