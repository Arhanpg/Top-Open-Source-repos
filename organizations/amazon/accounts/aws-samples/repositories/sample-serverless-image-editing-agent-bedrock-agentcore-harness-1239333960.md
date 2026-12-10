# aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness/blob/main/README.md)
- README blob SHA: faea27db60288e9674e1499fcf4e423ef1d0bb99
- README bytes captured: 18218
- README truncated at capture limit: False
- Repository ID: 1239333960
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Fully serverless image editing agent powered by Amazon Bedrock AgentCore harness. Edit images with natural language — the agent picks the right Stability AI tool (inpaint, outpaint, search-and-replace) with zero orchestration code.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:24:00+00:00

### Short excerpt (up to 300 words)

> The architecture of the To deploy this solution, See CONTRIBUTING for more

### README headings

- Build a Serverless Image Editing Agent with Amazon Bedrock AgentCore harness
- Image editing application
- Solution overview
- Creating the agent using configuration
- Attach memory for conversation persistence
- Declaring tools through AgentCore Gateway
- Per-invocation model and persona switching
- Switch model per invocation (Haiku for chat, Sonnet for edits)
- Switch persona per invocation (Real Estate, Retail, Automotive)
- Post-processing with shell commands (no token cost)
- Build a Python script and base64 encode it to avoid shell escaping issues
- Run on the microVM: no model reasoning, no tokens consumed
- Prerequisites
- Deploy the solution
- Walkthrough
- What the harness specifically reduced for this project
- When to use AgentCore Runtime instead
- Clean up
- Conclusion
- About the authors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The architecture of the

### Technology and requirements: Prerequisites

> To deploy this solution,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 95,743 |
| Python | 56,714 |
| Shell | 14,047 |
| CSS | 2,594 |
| JavaScript | 609 |
| HTML | 569 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, aws-amplify, konva, lucide-react, postcss, react, react-dom, react-konva, tailwindcss, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-21T23:48:10Z
- Last pushed: 2026-10-19T13:59:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness)
- [README](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-image-editing-agent-bedrock-agentcore-harness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
