# aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 87d70bcabe6151f9b465def8f5c9141ef5a845ac
- README bytes captured: 18840
- README truncated at capture limit: False
- Repository ID: 1253810387
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:14:52+00:00

### Short excerpt (up to 300 words)

> npm install -g aws-cdk ┌─────────────────────────────────────────────────────────┐ │ Developer Workstation cd bifrost-implementation/cdk && npm All three demos follow

### README headings

- AWS Bedrock Governance Demos
- 🎯 Choose Your Demo
- Demo #1: AgentCore Gateway with VS Code + GitHub Copilot
- Demo #2: Browser Chat with Team-Based Model Access
- Demo #3: Bifrost AI Gateway — Production-Ready Multi-Team LLM Gateway
- 🚨 These Demos Are INDEPENDENT
- Quick Comparison
- Common Questions
- "Which demo should I start with?"
- "What's the difference between Demo #2 and Demo #3?"
- "What if I don't have AgentCore access?"
- What's Inside Each Demo
- Demo #1 Contents (`gateway-url-ide-integration-demo/`)
- Demo #2 Contents (`team-rbac-bedrock-chat-demo/`)
- Demo #3 Contents (`bifrost-implementation/`)
- Getting Started
- Demo #3 — Bifrost AI Gateway (Recommended for production)
- 1. Install CDK
- 2. Install dependencies
- 3. Bootstrap CDK (first time only)
- 4. Deploy everything
- Demo #1 — AgentCore Gateway + VS Code
- Demo #2 — Browser Chat + Team RBAC
- Architecture Diagrams
- Demo #1 Architecture (AgentCore Gateway)
- Demo #2 Architecture (Direct Bedrock)
- Demo #3 Architecture (Bifrost AI Gateway)
- Use Cases
- Demo #1: Tool-Level RBAC
- Demo #2: Simple Model-Level RBAC

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install CDK

> npm install -g aws-cdk

### Architecture and design: Demo #1 Architecture (AgentCore Gateway)

> ┌─────────────────────────────────────────────────────────┐ │ Developer Workstation

### Technology and requirements: 2. Install dependencies

> cd bifrost-implementation/cdk && npm

### Limitations and security: Security Notes

> All three demos follow

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 109,037 |
| Shell | 79,848 |
| TypeScript | 70,434 |
| HTML | 54,131 |
| JavaScript | 8,672 |
| Makefile | 7,661 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- bifrost-implementation/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, typescript
- gateway-url-ide-integration-demo/npm-package/customer-gateway-proxy/package.json (capture: captured)
- team-rbac-bedrock-chat-demo/lambda/gateway-proxy/requirements.txt (capture: captured) — dependency clues: boto3, botocore, requests
- gateway-url-ide-integration-demo/DemoMcpGateway/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- gateway-url-ide-integration-demo/DemoMcpGateway/app/DemoMcpGateway/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-09-23T03:43:06Z
- Last pushed: 2026-11-04T16:17:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-gateway-rbac-with-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
