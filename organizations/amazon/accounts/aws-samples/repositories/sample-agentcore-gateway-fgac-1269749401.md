# aws-samples/sample-agentcore-gateway-fgac

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-gateway-fgac](https://github.com/aws-samples/sample-agentcore-gateway-fgac)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-gateway-fgac/blob/main/README.md)
- README blob SHA: bb8abfa509e99e196f27f8981cbffb81ff2409ec
- README bytes captured: 18538
- README truncated at capture limit: False
- Repository ID: 1269749401
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:08:46+00:00

### Short excerpt (up to 300 words)

> flowchart TD Client([Agent client]) AWS account with admin

### README headings

- End-to-end AgentCore Demo
- What's in here
- Architecture
- Deploying
- Prerequisites
- 1. Deploy the platform stack
- 2. Build and push the application image
- Wire the new image into tfvars and apply.
- 3. Bootstrap the database
- 4. Smoke-test the ALB JWT validation
- Either obtain a real user token via PKCE...
- ...or paste one from Okta's Token Preview tool.
- 5. Generate the OpenAPI spec for the Gateway
- 6. Deploy the agentcore stack
- 7. Apply post-`terraform apply` shims
- Testing the gateway
- 1. Derive a user token
- 2. Connect MCP Inspector to the gateway
- Provider gaps
- Cleaning up
- 1. Detach the policy engine from the gateway
- Verify — should print null.
- 2. Delete the Cedar policies inside the policy engine
- 3. Destroy the agentcore stack
- 4. Empty the ECR repository, then destroy the platform stack
- Out of scope

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart TD Client([Agent client])

### Technology and requirements: Prerequisites

> AWS account with admin

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 52,932 |
| Python | 24,024 |
| Shell | 10,044 |
| Dockerfile | 1,345 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/Dockerfile (capture: captured)
- app/pyproject.toml (capture: captured) — dependency clues: fastapi, psycopg, pydantic, pydantic-settings, sqlalchemy, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-10-23T10:25:08Z
- Last pushed: 2026-06-23T20:01:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-gateway-fgac)
- [README](https://github.com/aws-samples/sample-agentcore-gateway-fgac/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-gateway-fgac/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-gateway-fgac/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
