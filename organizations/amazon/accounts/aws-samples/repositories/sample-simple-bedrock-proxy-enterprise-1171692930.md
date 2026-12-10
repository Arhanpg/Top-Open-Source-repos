# aws-samples/sample-simple-bedrock-proxy-enterprise

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-simple-bedrock-proxy-enterprise](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise/blob/main/README.md)
- README blob SHA: e8a369de21cd3d779cdcbbbfd9183f519e6fcdde
- README bytes captured: 8167
- README truncated at capture limit: False
- Repository ID: 1171692930
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample Amazon Bedrock proxy demonstrating how developers can use any AI framework (LangChain, LangGraph, Strands Agents, CrewAI) through a centrally governed API Gateway with Cognito JWT authentication, request tracking, and response streaming — all transparent to the framework via boto3's event system.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:33:36+00:00

### Short excerpt (up to 300 words)

> cd src/client pip install 1. **Client authenticates** with AWS CLI configured with

### README headings

- Simple Amazon Bedrock Proxy for Enterprise Integration
- Supported Frameworks
- How It Works
- Application Inference Profile
- What Gets Tracked
- Prerequisites
- Deploy
- Run the Demos
- Set environment variables from stack outputs
- Install client dependencies
- Run any demo
- Project Structure
- Key Client Code
- Point boto3 at the proxy instead of real Bedrock
- Inject custom headers via boto3 event system
- Any framework works transparently
- Production Considerations
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install client dependencies

> cd src/client pip install

### Architecture and design: How It Works

> 1. **Client authenticates** with

### Technology and requirements: Prerequisites

> AWS CLI configured with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 43,138 |
| Shell | 1,973 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- src/authorizer/requirements.txt (capture: captured) — dependency clues: PyJWT
- src/client/requirements.txt (capture: captured) — dependency clues: boto3, crewai, langchain-aws, langgraph, requests, strands-agents
- src/proxy/requirements.txt (capture: captured) — dependency clues: fastapi, httpx, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-06T03:57:05Z
- Last pushed: 2026-03-05T10:27:33Z
- Topics: amazon-bedrock, api-gateway, aws-cdk, aws-samples, boto3, cognito, crewai, enterprise, fastapi, generative-ai, inference-profiles, jwt-authentication, lambda, langchain, langgraph, proxy, python, strands-agents, streaming

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise)
- [README](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise/issues)
- [Releases](https://github.com/aws-samples/sample-simple-bedrock-proxy-enterprise/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
