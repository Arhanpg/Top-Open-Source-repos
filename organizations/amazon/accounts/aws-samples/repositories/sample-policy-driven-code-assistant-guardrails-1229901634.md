# aws-samples/sample-policy-driven-code-assistant-guardrails

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-policy-driven-code-assistant-guardrails](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails/blob/main/README.md)
- README blob SHA: 80acb8bd8c1024965c0851999b217b6851f111f7
- README bytes captured: 11884
- README truncated at capture limit: False
- Repository ID: 1229901634
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:19:01+00:00

### Short excerpt (up to 300 words)

> The proxy (local_proxy/) forwards Python 3.12+ uv package The system prompt and

### README headings

- Code Assistant with Compliance Policy Enforcement
- Architecture
- Prerequisites
- Setup
- Edit .env with your values
- Environment Variables
- Running
- AgentCore proxy
- Local agent testing (Gradio UI + API endpoints)
- Connecting Claude Code
- Point at the local agent
- Or point at the AgentCore proxy
- Defense Layers
- 1. Code Assistant Agent (User Interaction)
- 2. Messages API
- 3. Safeguard Agent (gpt-oss-safeguard-120b)
- 4. Claude Model + Amazon Bedrock Guardrails
- Locked-Down System Prompt
- Compliance Policies
- Deploying to AgentCore
- Upload prompts and policies to S3
- Deploy to AgentCore (copies local_agent_testing/tools/ into the bundle automatically)
- Project Structure
- Security Considerations
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The proxy (local_proxy/) forwards

### Technology and requirements: Prerequisites

> Python 3.12+ uv package

### Limitations and security: Security Considerations

> The system prompt and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 72,743 |
| Shell | 2,445 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore-starter-toolkit, boto3, fastapi, gradio, python-dotenv, strands-agents, strands-agents-tools, uvicorn
- deployment/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-19T05:06:13Z
- Last pushed: 2026-05-20T13:30:26Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails)
- [README](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails/issues)
- [Releases](https://github.com/aws-samples/sample-policy-driven-code-assistant-guardrails/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
