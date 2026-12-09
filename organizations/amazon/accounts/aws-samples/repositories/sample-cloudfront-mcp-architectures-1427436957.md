# aws-samples/sample-cloudfront-mcp-architectures

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudfront-mcp-architectures](https://github.com/aws-samples/sample-cloudfront-mcp-architectures)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudfront-mcp-architectures/blob/main/README.md)
- README blob SHA: 7db1605add30f6ddf669a1bdb2d2b43fc5e8bad8
- README bytes captured: 22027
- README truncated at capture limit: False
- Repository ID: 1427436957
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Remote MCP servers behind Amazon CloudFront and AWS WAF: four AWS CDK apps, one per origin type (Bedrock AgentCore, API Gateway, EKS, Lambda Web Function), each with OAuth 2.0 authentication

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:51:36+00:00

### Short excerpt (up to 300 words)

> The patterns/ directory holds Four patterns for running See CONTRIBUTING for more

### README headings

- Architecture patterns for MCP servers behind Amazon CloudFront
- Why CloudFront and AWS WAF in front of an MCP server
- What is in this repository
- The four patterns
- Amazon Bedrock AgentCore (managed MCP endpoint)
- Amazon API Gateway (your own MCP server)
- Amazon EKS (your own MCP server)
- Lambda Web Function (your own MCP server)
- Comparing the four patterns
- Further details
- Authentication
- AWS WAF at the edge
- Observability with AWS WAF
- Caching
- Getting a token
- Further reading
- Contributors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is in this repository

> The patterns/ directory holds

### Architecture and design: Architecture patterns for MCP servers behind Amazon CloudFront

> Four patterns for running

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 54,150 |
| JavaScript | 35,673 |
| Dockerfile | 408 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v34, @types/node, aws-cdk, aws-cdk-lib, constructs, tsx, typescript
- server/Dockerfile (capture: captured)
- server/package.json (capture: captured) — dependency clues: @modelcontextprotocol/sdk, express, zod

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-17T18:22:57Z
- Last pushed: 2026-11-13T16:15:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudfront-mcp-architectures)
- [README](https://github.com/aws-samples/sample-cloudfront-mcp-architectures/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudfront-mcp-architectures/issues)
- [Releases](https://github.com/aws-samples/sample-cloudfront-mcp-architectures/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
