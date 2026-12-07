# aws-samples/sample-agentic-shopping-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-shopping-assistant](https://github.com/aws-samples/sample-agentic-shopping-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-shopping-assistant/blob/main/README.md)
- README blob SHA: 0a4ae90290f6ac1115f6faa03dd680e1a8f19ada
- README bytes captured: 3190
- README truncated at capture limit: False
- Repository ID: 1465009664
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

ARIA is a pluggable shopping assistant: a Strands agent on Amazon Bedrock AgentCore you extend through configuration. Plug in your catalog (OpenSearch hybrid search with Cohere Embed v4, or your own API), sign-in (Cognito or your OIDC provider) and tools behind AgentCore Gateway with Cedar policies. Deploys with AWS CDK, with a sample storefront.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:34:46+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- ARIA
- Packages
- Documentation
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,025,605 |
| TypeScript | 119,687 |
| Vue | 61,943 |
| Shell | 12,900 |
| CSS | 8,055 |
| Dockerfile | 3,668 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk
- packages/agent/Dockerfile (capture: captured)
- packages/agent/pyproject.toml (capture: captured) — dependency clues: aria-catalog, aria-contracts, aws-opentelemetry-distro, bedrock-agentcore, boto3, mcp, strands-agents, structlog
- packages/api/Dockerfile (capture: captured)
- packages/api/pyproject.toml (capture: captured) — dependency clues: aria-contracts, aws-opentelemetry-distro, boto3, fastapi, httpx, pyjwt, structlog, uvicorn
- packages/catalog/pyproject.toml (capture: captured) — dependency clues: boto3, opensearch-py

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-20T05:35:33Z
- Last pushed: 2026-11-20T05:30:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-shopping-assistant)
- [README](https://github.com/aws-samples/sample-agentic-shopping-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-shopping-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-shopping-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
