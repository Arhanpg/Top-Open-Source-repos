# aws-samples/sample-parliament-gpt

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-parliament-gpt](https://github.com/aws-samples/sample-parliament-gpt)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-parliament-gpt/blob/main/README.md)
- README blob SHA: 3c23be55b5b741e1137ae41a98b19e140d4e7b97
- README bytes captured: 17427
- README truncated at capture limit: False
- Repository ID: 1338725792
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:00:38+00:00

### Short excerpt (up to 300 words)

> User → CloudFront (TLS) 1. **AWS account** with What the deployed stacks

### README headings

- ParlamentGPT
- Covered parliaments
- Architecture
- Prerequisites
- Deployment
- 1. Bootstrap CDK (once per account/region)
- 2. Deploy all stacks
- 3. Fill the source API-key secrets
- 4. Access the app
- Configuration
- Authentication & users
- Chat sessions, Confidential & Debug modes
- Testing
- Project structure
- Costs
- Before running this in production
- Security considerations
- Local development
- Agent (needs AWS creds for Bedrock + a reachable Gateway, see agent/.env.example)
- Frontend against the local agent
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> User → CloudFront (TLS)

### Technology and requirements: Prerequisites

> 1. **AWS account** with

### Limitations and security: Security considerations

> What the deployed stacks

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 426,493 |
| TypeScript | 191,415 |
| CSS | 15,948 |
| Makefile | 7,428 |
| Dockerfile | 4,869 |
| Shell | 2,242 |
| JavaScript | 651 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- agent/Dockerfile (capture: captured)
- agent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, pytest, pytest-cov, respx, strands-agents, strands-agents-tools
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, strands-agents, strands-agents-tools
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @swc/core, @types/jest, @types/node, @types/react, @types/react-dom, jest, jose, next, react, react-dom, react-markdown, remark-gfm, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-11-23T08:18:03Z
- Last pushed: 2026-11-21T08:25:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-parliament-gpt)
- [README](https://github.com/aws-samples/sample-parliament-gpt/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-parliament-gpt/issues)
- [Releases](https://github.com/aws-samples/sample-parliament-gpt/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
