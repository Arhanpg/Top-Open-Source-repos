# aws-samples/sample-aws-chatgpt-app-hosting

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-chatgpt-app-hosting](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting/blob/main/README.md)
- README blob SHA: f6c07f1bf829aa278063cc41fd2b06392d0a5205
- README bytes captured: 22674
- README truncated at capture limit: False
- Repository ID: 1181226691
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:27:35+00:00

### Short excerpt (up to 300 words)

> npm install -g @aws/agentcore@0.31.1 ChatGPT ──(MCP, no auth)──▶ AWS CLI with credentials See CONTRIBUTING for more

### README headings

- Host a ChatGPT App MCP Server on Amazon Bedrock AgentCore
- Why the AgentCore CLI
- What the app does
- Architecture
- Prerequisites
- 0. Install the CLI
- 1. Point the project at your account
- 2. Add the MCP server as a runtime
- 3. Add the gateway ChatGPT connects to
- 4. Validate and preview
- 5. Deploy
- 6. See what you deployed
- 7. Load the catalog
- 8. Call a tool on the deployed runtime
- 9. Connect ChatGPT
- Verify without ChatGPT
- 10. Watch it run
- 11. Iterate locally
- The cart table is read from DYNAMODB_CART_TABLE; it defaults to coffee-cart (the deployed
- table name), so you only need to export it if you renamed the table.
- terminal 1
- terminal 2
- 12. Clean up
- Adding authentication
- Troubleshooting
- Updating the catalog
- What's still hand-written, and why
- Project structure
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 0. Install the CLI

> npm install -g @aws/agentcore@0.31.1

### Architecture and design: Architecture

> ChatGPT ──(MCP, no auth)──▶

### Technology and requirements: Prerequisites

> AWS CLI with credentials

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 104,668 |
| TypeScript | 63,062 |
| HTML | 60,339 |
| JavaScript | 225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mcp_server/pyproject.toml (capture: captured) — dependency clues: anyio, boto3, fastmcp, hypothesis, idna, mcp, opensearch-py, pytest, requests, requests-aws4auth, starlette, urllib3, uvicorn
- agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-10-15T20:13:22Z
- Last pushed: 2026-10-29T02:59:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting)
- [README](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting/issues)
- [Releases](https://github.com/aws-samples/sample-aws-chatgpt-app-hosting/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
