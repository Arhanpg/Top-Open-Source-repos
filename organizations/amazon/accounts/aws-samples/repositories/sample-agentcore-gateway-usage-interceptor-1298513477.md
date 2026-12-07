# aws-samples/sample-agentcore-gateway-usage-interceptor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-gateway-usage-interceptor](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor/blob/main/README.md)
- README blob SHA: 86cfcea5414330b67666bf06956833b6d6987792
- README bytes captured: 17748
- README truncated at capture limit: False
- Repository ID: 1298513477
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:11:09+00:00

### Short excerpt (up to 300 words)

> Amazon Bedrock **AgentCore Gateway** **Per-user, per-team, per-model token A single inference request

### README headings

- Guidance for per-user cost attribution and hard budget enforcement on Amazon Bedrock AgentCore Gateway
- Table of contents
- Overview
- Why cost governance matters
- Problem statement
- Architecture overview
- Key features
- Deployment
- Testing
- 1. Configure the auth helper (one-time)
- AgentCore Gateway sample — auth helper
- 2. Wire the CLI you want to test
- 3. Verify the three side effects
- 1. RESPONSE Lambda logged the call
- 2. Your spend row exists in DynamoDB
- 3. CloudWatch EMF metrics landed (~30s propagation)
- 4. Test the budget cap
- → CLI surfaces a BUDGET_EXCEEDED error with limit_hit=daily and resets_at
- How it works
- Configuration
- Performance
- Operations
- Cleanup
- 1. Delete the stack. The custom resource detaches interceptors + deletes the
- inference target before CFN deletes the Gateway resource (verified clean).
- 2. SpendTable, KMS CMK, and the S3 archive bucket are DeletionPolicy: Retain.
- Delete them manually when you're sure you don't need the history.
- (find your S3 archive bucket in the stack Outputs before deleting it)
- Repository structure
- Additional resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Amazon Bedrock **AgentCore Gateway**

### Features and capabilities: Key features

> **Per-user, per-team, per-model token

### Architecture and design: How it works

> A single inference request

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 46,870 |
| HTML | 45,474 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-10-07T21:03:57Z
- Last pushed: 2026-08-06T15:35:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor)
- [README](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-gateway-usage-interceptor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
