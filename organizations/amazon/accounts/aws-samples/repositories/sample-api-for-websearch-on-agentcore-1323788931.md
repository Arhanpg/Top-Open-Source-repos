# aws-samples/sample-api-for-websearch-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-api-for-websearch-on-agentcore](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore/blob/main/README.md)
- README blob SHA: b83eef22f0dac5f0644a4c3809b4e964fdfe7256
- README bytes captured: 11055
- README truncated at capture limit: False
- Repository ID: 1323788931
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A hosted MCP web-search service on AWS. Fronts Amazon Bedrock AgentCore Gateway's WebSearch with API Gateway + Lambda, so any MCP-over-HTTP client connects with just one endpoint URL and one API key — no local process, no client-side AWS credentials, no OAuth flow. Deployed with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:39:33+00:00

### Short excerpt (up to 300 words)

> Add this block to MCP Client (Claude Desktop, pip install -e ".[dev]" See CONTRIBUTING for more

### README headings

- simple-websearch-mcp
- Why this project
- Quick Start (for client users)
- The `web_search` Tool
- Limits & Constraints
- Acceptable Use
- Operating the server
- Architecture
- Endpoint type
- Deploy
- Deploy gateway stack first
- Deploy API stack second (depends on gateway)
- Optional: Domain denylist
- Optional: Filter results with no URL
- Authentication & Key Management
- Configure usage-plan limits
- Key management
- Install dependencies (if not already)
- Create a new API key (prints a ready-to-paste client config block)
- List all keys
- Revoke a key
- Show per-key usage (auto-discovers the Lambda log groups)
- Usage Analysis
- Verify Deployment
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start (for client users)

> Add this block to

### Architecture and design: Architecture

> MCP Client (Claude Desktop,

### Technology and requirements: Install dependencies (if not already)

> pip install -e ".[dev]"

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 116,025 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: black, boto3, botocore, httpx, mypy, pytest, pytest-asyncio, ruff
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-20T21:03:08Z
- Last pushed: 2026-08-05T08:58:39Z
- Topics: api-gateway, aws-cdk, aws-lambda, bedrock-agentcore, mcp, usage-analytics, websearch

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore)
- [README](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-api-for-websearch-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
