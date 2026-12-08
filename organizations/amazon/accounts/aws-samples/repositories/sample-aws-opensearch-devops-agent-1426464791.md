# aws-samples/sample-aws-opensearch-devops-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-opensearch-devops-agent](https://github.com/aws-samples/sample-aws-opensearch-devops-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-opensearch-devops-agent/blob/main/README.md)
- README blob SHA: d6223680c1511e0330ba5d115377bdf6a8f6bf6c
- README bytes captured: 13114
- README truncated at capture limit: False
- Repository ID: 1426464791
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Self-driving incident response: Amazon OpenSearch Service observability + AWS DevOps Agent for automatic detection, root-cause analysis, and remediation

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:59:11+00:00

### Short excerpt (up to 300 words)

> **No human in the bash ./scenarios/verify.sh Export CDK_DEFAULT_ACCOUNT 1. **Amazon EC2** runs An AWS account with TLS 1.2+ everywhere; the

### README headings

- Autonomous Incident Response with Amazon OpenSearch Service and AWS DevOps Agent
- What it looks like
- Start here
- Architecture
- Key features
- Prerequisites
- Deployment
- 1. Deploy the observability platform (Part 1) from the upstream OpenSearch project
- into a VPC: https://observability.opensearch.org/docs/deploy/aws/
- See observability-stack/README.md for the coordinates Part 2 needs.
- 2. Build the OpenSearch MCP image in-account with AWS CodeBuild (no local Docker)
- 3. Store the DevOps Agent webhook secret in AWS Secrets Manager
- 4. Deploy detection + agent integration (supply ALL obs-stack coordinates)
- 5. Install monitors/rules + the OpenSearch->SNS role, then verify the loop (read-only)
- Running the demo
- OpenTelemetry Astronomy Shop: induce a payment failure
- (trips the log error-rate and Amazon Managed Service for Prometheus PromQL monitors)
- GenAI travel-planner: drive weather-agent latency + errors (trips the two GenAI monitors)
- Detection monitors
- Cost
- Cleanup
- then manually: delete the OpenSearch Service domain and the Amazon Managed Service for Prometheus workspace
- Security
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key features

> **No human in the

### Getting started and usage: 5. Install monitors/rules + the OpenSearch->SNS role, then verify the loop (read-only)

> bash ./scenarios/verify.sh Export CDK_DEFAULT_ACCOUNT

### Architecture and design: Architecture

> 1. **Amazon EC2** runs

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> TLS 1.2+ everywhere; the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 270,950 |
| Shell | 41,261 |
| Dockerfile | 3,889 |
| JavaScript | 534 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- devops-agent-integration/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-sdk-client-mock, constructs, esbuild, fast-check, jest, ts-jest, ts-node, typescript
- devops-agent-integration/mcp-servers/opensearch/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-30T08:28:29Z
- Last pushed: 2026-10-30T08:29:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-opensearch-devops-agent)
- [README](https://github.com/aws-samples/sample-aws-opensearch-devops-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-opensearch-devops-agent/issues)
- [Releases](https://github.com/aws-samples/sample-aws-opensearch-devops-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
