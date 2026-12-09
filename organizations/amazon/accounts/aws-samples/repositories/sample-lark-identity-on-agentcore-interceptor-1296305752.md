# aws-samples/sample-lark-identity-on-agentcore-interceptor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lark-identity-on-agentcore-interceptor](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor/blob/main/README.md)
- README blob SHA: bee7ff1453e24115fd41814f05259daa9931be88
- README bytes captured: 19236
- README truncated at capture limit: False
- Repository ID: 1296305752
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enterprise identity on Amazon Bedrock AgentCore with Lark (Feishu) as the IdP. A Gateway Request Interceptor forwards the user's identity and injects a per-user credential — the agent never holds it — so downstream MCP tools act as the user against Lark and reach only what that user can.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:44:27+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────┐ Lark desktop web This is a **reference

### README headings

- Lark Identity on AgentCore — Gateway Interceptor
- Which variant to use
- Architecture
- Layout
- Deploy
- or: scripts/deploy.sh       # run every step in order
- Tear down
- or: scripts/destroy.sh --yes  # skip the prompt
- Lark console setup (do this once, in order)
- Test
- Cost
- Security considerations
- Deployment status
- Build & deploy notes (learned the hard way)
- Notes & limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────┐ Lark desktop web

### Limitations and security: Security considerations

> This is a **reference

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 141,180 |
| Shell | 24,831 |
| JavaScript | 11,725 |
| CSS | 3,738 |
| HTML | 1,716 |
| Dockerfile | 1,173 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, constructs
- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: PyJWT, aiohttp, aws-opentelemetry-distro, bedrock-agentcore, cryptography, mcp, strands-agents
- lambda/router/requirements.txt (capture: captured) — dependency clues: cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-19T11:22:04Z
- Last pushed: 2026-10-10T05:16:02Z
- Topics: agentcore-gateway, agentcore-memory, agentcore-runtime, bedrock-agentcore, enterprise-identity, gateway-interceptor, lark-oauth

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor)
- [README](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor/issues)
- [Releases](https://github.com/aws-samples/sample-lark-identity-on-agentcore-interceptor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
