# aws-samples/sample-multi-agent-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-on-agentcore](https://github.com/aws-samples/sample-multi-agent-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-on-agentcore/blob/main/README.md)
- README blob SHA: c39112d52cc17969faa88845daaab0ae5a698510
- README bytes captured: 22368
- README truncated at capture limit: False
- Repository ID: 1200850027
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T19:02:04+00:00

### Short excerpt (up to 300 words)

> The system is composed AWS CLI configured (aws See CONTRIBUTING for more

### README headings

- Multi-Agent Concierge on Amazon Bedrock AgentCore
- Architecture
- Meta Tool Pattern
- Request Flow
- Project Structure
- Sub-agents
- Where Sub-agents Live: Runtime vs Gateway vs Registry
- Prerequisites
- Deployment
- Running the Frontend
- CDK Stacks
- Authentication & Access Control
- User Auth (inbound)
- RBAC A — Role-based data scoping via IAM
- RBAC B — Delegated access to 3rd-party APIs (not implemented)
- Client Auth (outbound)
- DynamoDB table design
- AgentCore Registry
- Key Design Decisions
- Cost Tracking per Agent
- Setup
- Production Considerations
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The system is composed

### Technology and requirements: Prerequisites

> AWS CLI configured (aws

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 230,966 |
| Python | 191,644 |
| Shell | 8,533 |
| JavaScript | 3,503 |
| Dockerfile | 2,119 |
| CSS | 1,608 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-ssm, @types/node, @types/react, @types/react-dom, autoprefixer, clsx, lucide-react, next, postcss, react, react-dom, react-markdown, recharts, remark-gfm, tailwind-merge, tailwindcss
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- agents/orchestrator/Dockerfile (capture: captured)
- agents/orchestrator/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, httpx, mcp, pydantic, strands-agents, uvicorn
- agents/components/finance/Dockerfile (capture: captured)
- agents/components/finance/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, boto3, mcp, strands-agents, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 6
- Last updated: 2026-12-01T03:34:26Z
- Last pushed: 2026-07-28T20:02:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-on-agentcore)
- [README](https://github.com/aws-samples/sample-multi-agent-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
