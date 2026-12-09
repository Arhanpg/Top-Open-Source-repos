# aws-samples/sample-mcp-identity-proxy-for-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-identity-proxy-for-aws](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws/blob/main/README.md)
- README blob SHA: 024eb39ca19f73d32d9bceb23e7b802b33895ee6
- README bytes captured: 17204
- README truncated at capture limit: False
- Repository ID: 1317231610
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Client-side MCP proxy that injects OAuth bearer tokens or API keys (via Amazon Bedrock AgentCore Identity or static credentials) for MCP servers using OAuth or API-key authentication, such as AgentCore Gateway inbound authorization.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:15:39+00:00

### Short excerpt (up to 300 words)

> Requires Python 3.10+ and ┌──────────────┐ stdio ┌──────────────────────────────────┐ HTTPS The proxy exposes the

### README headings

- mcp-identity-proxy-for-aws
- Why this exists
- Architecture
- Feasibility (verified)
- Install
- From source with uv
- Run it
- Auth strategies
- Usage examples
- AgentCore Gateway (OAuth / JWT inbound, machine‑to‑machine)
- AgentCore Gateway (3‑legged OAuth, on behalf of a user)
- API‑key‑protected MCP server (key stored in AgentCore Identity)
- AWS‑signed JWT (gateway trusts your AWS account as an OIDC issuer)
- Static bearer / API key (local dev, simple servers)
- MCP client configuration (Kiro CLI / Claude Desktop)
- CLI reference
- AWS permissions
- How it works internally
- Development
- Security notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> Requires Python 3.10+ and

### Architecture and design: Architecture

> ┌──────────────┐ stdio ┌──────────────────────────────────┐ HTTPS

### Limitations and security: Security notes

> The proxy exposes the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 67,321 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, fastmcp, httpx, mcp, pydantic, pyright, pytest, pytest-asyncio, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-26T01:59:40Z
- Last pushed: 2026-11-01T23:35:54Z
- Topics: agentcore, aws, bedrock, mcp, oauth, proxy, sample-code

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws)
- [README](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-identity-proxy-for-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
