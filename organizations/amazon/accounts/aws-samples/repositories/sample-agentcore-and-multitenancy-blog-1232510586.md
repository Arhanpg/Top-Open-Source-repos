# aws-samples/sample-agentcore-and-multitenancy-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-and-multitenancy-blog](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog/blob/main/README.md)
- README blob SHA: e23226011cb221fcd7b6a3903a598c00d2b05397
- README bytes captured: 7750
- README truncated at capture limit: False
- Repository ID: 1232510586
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:55:10+00:00

### Short excerpt (up to 300 words)

> Healthcare staff can search, Per-tenant cost tracking via: AWS account with Bedrock

### README headings

- Multi-Tenant Healthcare Agent with Amazon Bedrock AgentCore
- What It Does
- Quick Start
- Prerequisites
- Deploy
- Run the Web UI
- Example Chat Queries
- Cleanup
- Multi-Tenancy Patterns Demonstrated
- 1. Data Isolation — Knowledge Base Metadata Filtering (via AgentCore Gateway)
- agent/agent.py — trusted wrapper injects clinic_id, then calls the gateway
- 2. Memory Isolation — Hierarchical actor_id
- e.g., "premium-hospital-a-04684408-00d1-7087-e9c6-e033aff7f0ee"
- 3. Tier-Based Routing — Single Agent, Config-Driven
- 4. Layered Authentication & Tenant Identity — Cognito JWT
- 5. Cost Attribution — Bedrock Projects + Structured Usage Logging
- 6. Gateway Header Propagation
- Project Structure
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> Healthcare staff can search,

### Getting started and usage: 5. Cost Attribution — Bedrock Projects + Structured Usage Logging

> Per-tenant cost tracking via:

### Technology and requirements: Prerequisites

> AWS account with Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 389,885 |
| Shell | 37,787 |
| Dockerfile | 712 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: PyYAML, aws-bedrock-token-generator, bedrock-agentcore, boto3, botocore, fastmcp, mcp, openai, opentelemetry-api, opentelemetry-sdk, pydantic, requests, requests-aws4auth, strands-agents
- prerequisite/lambda/python/requirements.txt (capture: captured) — dependency clues: PyJWT, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 2
- Last updated: 2026-11-03T00:00:20Z
- Last pushed: 2026-11-18T18:45:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog)
- [README](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-and-multitenancy-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
