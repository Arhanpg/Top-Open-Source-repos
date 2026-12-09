# aws-samples/sample-devops-agent-orchestrator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-agent-orchestrator](https://github.com/aws-samples/sample-devops-agent-orchestrator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-agent-orchestrator/blob/main/README.md)
- README blob SHA: a60570193aff8882b69567064db167ff172f0de5
- README bytes captured: 21171
- README truncated at capture limit: False
- Repository ID: 1332471398
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Collect AWS DevOps Agent topology and investigations from every account in an organization, centralize them in an S3 bucket in a hub account, build a Neptune Analytics graph of cross-account service relationships, and make it all queryable through an Amazon Bedrock managed knowledge base chat.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:17:37+00:00

### Short excerpt (up to 300 words)

> AWS DevOps Agent learns *Full solution: the Amplify-hosted An **AWS Organization** with **Optional script flags** Beyond

### README headings

- Guidance for Enterprise DevOps Agent Observatory on AWS
- Table of Contents
- Overview
- Architecture
- Knowledge base
- Cost
- Sample Cost Table
- Prerequisites
- Operating System
- Third-party tools
- AWS account requirements
- Supported Regions
- Deployment Steps
- Deployment Validation
- Running the Guidance
- Next Steps
- Cleanup
- Neptune graph + snapshots + load role                      (HUB creds)
- Managed KB + data sources + KB role (leaves S3 docs)       (HUB creds)
- The cross-account assumed role, org-wide (StackSet + mgmt)  (MANAGEMENT creds)
- FAQ, known issues, additional considerations, and limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> AWS DevOps Agent learns

### Architecture and design: Architecture

> *Full solution: the Amplify-hosted

### Technology and requirements: AWS account requirements

> An **AWS Organization** with

### Limitations and security: FAQ, known issues, additional considerations, and limitations

> **Optional script flags** Beyond

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,003,705 |
| Python | 191,207 |
| Dockerfile | 1,820 |
| HTML | 316 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pipeline/Dockerfile (capture: captured)
- pipeline/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- webapp/package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-lambda, @aws-sdk/client-neptune-graph, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-sfn, @aws/durable-execution-sdk-js, @devops-observatory/shared-types, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, aws-cdk-lib, aws-jwt-verify, constructs, react, react-dom
- webapp/packages/shared-types/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-10-31T19:00:04Z
- Last pushed: 2026-12-04T13:46:22Z
- Topics: devops-agent, devops-agent-mcp, devops-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-agent-orchestrator)
- [README](https://github.com/aws-samples/sample-devops-agent-orchestrator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-agent-orchestrator/issues)
- [Releases](https://github.com/aws-samples/sample-devops-agent-orchestrator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
