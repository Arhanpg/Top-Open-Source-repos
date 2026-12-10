# aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen/blob/main/README.md)
- README blob SHA: e7ad9604ed6fa8e4dec635dbd3361cacbf44ce52
- README bytes captured: 33629
- README truncated at capture limit: False
- Repository ID: 1270486998
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Private AI agent with WebSocket streaming over CloudFront VPC Origins and the next generation of OpenSearch Serverless for knowledge retrieval

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:29:50+00:00

### Short excerpt (up to 300 words)

> Reviewing partner contracts by Before you begin, make

### README headings

- Solution overview
- Deploy the solution
- Prerequisites
- Deploy the stacks
- How the WebSocket reaches a private origin
- Encrypting the hop between CloudFront and the internal ALB
- Next generation of Amazon OpenSearch Serverless for retrieval
- Tracing four interactions end to end
- Flow A, connection setup
- Flow B, signing in
- Flow C, asking a question
- Flow D, uploading a document and running the analysis
- Test the solution
- Clean up
- Cost considerations
- Conclusion
- About the authors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Reviewing partner contracts by

### Technology and requirements: Prerequisites

> Before you begin, make

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 206,902 |
| TypeScript | 194,164 |
| HTML | 57,908 |
| Shell | 41,048 |
| JavaScript | 4,589 |
| Dockerfile | 4,032 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- cdk/seed/requirements.txt (capture: captured) — dependency clues: boto3, botocore, opensearch-py, pypdf, requests-aws4auth
- cdk/src/container/agent/Dockerfile (capture: captured)
- cdk/src/container/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, fastapi, opensearch-py, pydantic, requests-aws4auth, strands-agents, uvicorn, websockets
- cdk/src/container/proxy/Dockerfile (capture: captured)
- cdk/src/container/proxy/requirements.txt (capture: captured) — dependency clues: boto3, botocore, fastapi, opensearch-py, pypdf, python-docx, python-jose, python-multipart, requests-aws4auth, uvicorn, websockets

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-16T00:46:20Z
- Last pushed: 2026-10-17T12:49:26Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen)
- [README](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen/issues)
- [Releases](https://github.com/aws-samples/sample-private-ai-agent-websocket-vpc-origins-opensearch-nextgen/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
