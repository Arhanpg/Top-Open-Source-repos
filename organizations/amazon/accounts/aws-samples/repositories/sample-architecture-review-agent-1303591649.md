# aws-samples/sample-architecture-review-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-architecture-review-agent](https://github.com/aws-samples/sample-architecture-review-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-architecture-review-agent/blob/main/README.md)
- README blob SHA: e98c9d85143454ed05786de4e9f32218e6eff8cb
- README bytes captured: 9552
- README truncated at capture limit: False
- Repository ID: 1303591649
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:47:12+00:00

### Short excerpt (up to 300 words)

> The agent combines three pip install -r requirements.txt An AI-powered sample agent Python 3.13+ (client deps:

### README headings

- Sample architecture review agent
- What It Does
- Architecture
- Prerequisites
- Deployment
- 1. Setup
- Create virtual environment
- Install dependencies
- 2. Configure Deployment Target
- 3. Deploy
- 4. Verify Deployment
- Check deployment status (shows runtime, gateway, memory, policy engine ARNs)
- Review the included test template (a full review takes ~90s)
- Usage
- Review a CloudFormation template asynchronously
- Invoke the review agent with your CloudFormation template:
- Review a CloudFormation template synchronously
- Focus on Specific Pillars
- Provide Workload Context
- Validate denied policy invocation
- Observability
- Configuration Files
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> The agent combines three

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: Sample architecture review agent

> An AI-powered sample agent

### Technology and requirements: Prerequisites

> Python 3.13+ (client deps:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 380,552 |
| TypeScript | 4,490 |
| JavaScript | 2,961 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pyyaml, requests, strands-agents
- src/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, pyyaml, strands-agents
- src/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pyyaml, strands-agents
- archreviewagent/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- archreviewagent/app/mcp/aws-docs/pyproject.toml (capture: captured)
- archreviewagent/app/mcp/aws-docs/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-10-05T07:10:05Z
- Last pushed: 2026-10-17T13:47:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-architecture-review-agent)
- [README](https://github.com/aws-samples/sample-architecture-review-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-architecture-review-agent/issues)
- [Releases](https://github.com/aws-samples/sample-architecture-review-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
