# aws-samples/sample-devops-agent-custom-mcp-skills

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-agent-custom-mcp-skills](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills/blob/main/README.md)
- README blob SHA: 8b8da33f1790322d5220b9d812827c7db54a3bfc
- README bytes captured: 17593
- README truncated at capture limit: False
- Repository ID: 1250273462
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:14:49+00:00

### Short excerpt (up to 300 words)

> These commands assume us-west-2. These commands assume us-west-2. ┌───────────────────────────┐ │ AWS DevOps You also need an This is a PoC

### README headings

- AWS DevOps Agent — Custom MCP Server and Skills (PoC)
- What this code does
- Repository layout
- Architecture (deployed by the CDK stack)
- Prerequisites
- Quick start (about 10 minutes)
- 1. Install CDK dependencies and bootstrap
- 2. Deploy the stack
- 3. Retrieve the API key
- 4. Verify the server is up
- 4a. /health is intentionally unauthenticated (App Runner liveness probe)
- Expected: {"status":"ok","mode":"demo"}
- 4b. The auth wall blocks unauthenticated requests
- Expected: HTTP 401, body {"error":"unauthorized"}
- 4c. With the API key, MCP initialize succeeds
- Expected: HTTP 200, an Mcp-Session-Id header, and an SSE event with
- result.serverInfo.name = "enterprise-ops-tools"
- 5. Register the MCP server with AWS DevOps Agent
- 6. Upload the sample skills
- Updating the MCP server
- Switching to production mode
- 1. Populate the placeholder secrets with real read-only credentials
- 2. Redeploy with production mode
- Local testing
- Demo mode, fake key for local testing
- In another shell
- Security model
- Pre-commit hooks (recommended for contributors)
- Troubleshooting
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Quick start (about 10 minutes)

> These commands assume us-west-2.

### Getting started and usage: Quick start (about 10 minutes)

> These commands assume us-west-2.

### Architecture and design: Architecture (deployed by the CDK stack)

> ┌───────────────────────────┐ │ AWS DevOps

### Technology and requirements: Prerequisites

> You also need an

### Limitations and security: Security model

> This is a PoC

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 37,968 |
| Dockerfile | 1,632 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- mcp_server/Dockerfile (capture: captured)
- mcp_server/requirements.txt (capture: captured) — dependency clues: boto3, httpx, mcp, psycopg2-binary, starlette, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-05-29T04:37:12Z
- Last pushed: 2026-05-27T12:31:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills)
- [README](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills/issues)
- [Releases](https://github.com/aws-samples/sample-devops-agent-custom-mcp-skills/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
