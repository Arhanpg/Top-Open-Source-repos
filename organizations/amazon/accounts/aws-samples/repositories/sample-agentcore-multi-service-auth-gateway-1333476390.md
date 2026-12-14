# aws-samples/sample-agentcore-multi-service-auth-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-multi-service-auth-gateway](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway/blob/main/README.md)
- README blob SHA: 42ab6f6164f4286d6ddbb50dd66435d2839da76c
- README bytes captured: 17979
- README truncated at capture limit: False
- Repository ID: 1333476390
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T07:41:42+00:00

### Short excerpt (up to 300 words)

> The focus here is **AWS CLI v2 ≥

### README headings

- Multi-service authentication with Amazon Bedrock AgentCore Gateway
- Prerequisites
- Identity setup: two options
- Configuration
- edit config.env: set AWS_REGION and ACCOUNT_ID to start
- Step-by-step
- 1. Deploy the internal runtime (IAM target)
- 2. Create the M2M Cognito pool (needed before the CI/CD runtime)
- 3. Deploy the CI/CD runtime (2LO target) with CUSTOM_JWT (M2M) inbound
- 4. Create the inbound Cognito pool (gateway JWT auth)
- 5. Create the credential providers (M2M + GitHub)
- 6. Create the gateway service role
- set GATEWAY_SERVICE_ROLE in config.env, e.g. AgentCoreGatewayRole-use2
- 7. Create the gateway
- 8. Attach the three targets
- Test the demo
- IAM + 2LO (no user consent needed)
- GitHub 3LO (per-user consent, once)
- Recovering a stuck 3LO authorization
- Run it from a coding agent (Kiro / Claude Code / Cursor)
- Cleanup
- Repository layout
- About this example
- Generalizing the M2M (2LO) target

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About this example

> The focus here is

### Technology and requirements: Prerequisites

> **AWS CLI v2 ≥

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 26,253 |
| Python | 11,875 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- servers/cicd-mcp-server/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, mcp
- servers/internal-mcp-server/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-12-07T16:33:41Z
- Last pushed: 2026-11-20T21:40:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway)
- [README](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-multi-service-auth-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
