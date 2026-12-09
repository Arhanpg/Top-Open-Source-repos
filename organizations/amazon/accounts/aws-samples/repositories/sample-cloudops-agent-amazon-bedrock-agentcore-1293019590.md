# aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore/blob/main/README.md)
- README blob SHA: b70e5c55ee1cb3b0f231e63e8150d608e3a732c5
- README bytes captured: 30780
- README truncated at capture limit: False
- Repository ID: 1293019590
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS sample for deploying a CloudOps agent with Amazon Bedrock AgentCore, MCP tools, identity, policy controls, memory, and AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:52:49+00:00

### Short excerpt (up to 300 words)

> flowchart TB accTitle: CloudOps Use a **disposable AWS **Demonstrated controls:** Cognito sign-in

### README headings

- CloudOps agent on Amazon Bedrock AgentCore
- Demo
- Architecture
- Getting started
- 1. Prerequisites and costs
- 2. Clone and select the environment
- Require Destination=CloudWatchLogs and Status=ACTIVE before proceeding.
- 3. Deploy the backend with `make`
- 4. Publish the frontend and configure it
- 5. Sign in and send the first query
- Local full-stack development
- Extend this sample
- Evaluations
- Verification and troubleshooting
- Verifying telemetry (advanced)
- Troubleshooting
- Security & limitations
- Cleanup
- Contributing and help
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart TB accTitle: CloudOps

### Technology and requirements: 1. Prerequisites and costs

> Use a **disposable AWS

### Limitations and security: Security & limitations

> **Demonstrated controls:** Cognito sign-in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 837,795 |
| TypeScript | 387,156 |
| Shell | 68,678 |
| CSS | 12,394 |
| Dockerfile | 3,313 |
| Makefile | 2,488 |
| HTML | 398 |
| JavaScript | 190 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- agentcore/Dockerfile (capture: captured)
- agentcore/requirements.txt (capture: captured) — dependency clues: anyio, aws-opentelemetry-distro, bedrock-agentcore, boto3, botocore, httpx, mcp, requests-aws4auth, strands-agents
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, typescript
- evaluations/pyproject.toml (capture: captured) — dependency clues: boto3, opentelemetry-sdk, strands-agents
- frontend/package.json (capture: captured) — dependency clues: @assistant-ui/react, @aws-amplify/ui-react, @aws-crypto/sha256-js, @aws-sdk/credential-providers, @smithy/signature-v4, @tailwindcss/vite, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @types/uuid, @vitejs/plugin-react, aws-amplify, class-variance-authority, clsx, fast-check, jsdom, lucide-react, radix-ui

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 2
- Last updated: 2026-10-16T05:02:01Z
- Last pushed: 2026-10-19T01:51:20Z
- Topics: aiops, amazon-bedrock, amazon-bedrock-agentcore, aws-cdk, aws-samples, cloudops, generative-ai, mcp, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-cloudops-agent-amazon-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
