# aws-samples/sample-lark-identity-on-agentcore-native

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lark-identity-on-agentcore-native](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native/blob/main/README.md)
- README blob SHA: 337bb0f913435e5013276a994300c7fe920cda4c
- README bytes captured: 21966
- README truncated at capture limit: False
- Repository ID: 1296308041
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enterprise identity on Amazon Bedrock AgentCore with Lark (Feishu) as the IdP. Every turn arrives as a signed per-user JWT, and that user's Lark token lives in the AgentCore Identity Token Vault (OAuth 3LO) — stored and refreshed natively, no self-managed store. MCP tools act as the user against Lark, reaching only what that user can.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:44:51+00:00

### Short excerpt (up to 300 words)

> ┌──────────── AgentCore Identity ────────────┐ This is a **reference

### README headings

- Lark Identity on AgentCore — AgentCore Identity
- Architecture
- Layout
- Deploy
- Tear down
- or: scripts/destroy.sh --yes  # skip the prompt
- Lark console setup
- Letting more people in
- Chat commands
- Test
- Cost
- Security considerations
- Notes & limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌──────────── AgentCore Identity ────────────┐

### Limitations and security: Security considerations

> This is a **reference

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 211,588 |
| Shell | 50,383 |
| JavaScript | 7,372 |
| Dockerfile | 3,154 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: aiohttp, aws-opentelemetry-distro, bedrock-agentcore, httpx, mcp, strands-agents
- probe/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, mcp
- lambda/router/requirements.txt (capture: captured) — dependency clues: cryptography
- mcp-servers/lark-cli/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-09-17T17:58:07Z
- Last pushed: 2026-10-09T23:38:02Z
- Topics: 3lo, agentcore-identity, agentcore-memory, agentcore-runtime, bedrock-agentcore, custom-jwt, enterprise-identity, feishu, lark-oauth, mcp, token-vault

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native)
- [README](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native/issues)
- [Releases](https://github.com/aws-samples/sample-lark-identity-on-agentcore-native/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
