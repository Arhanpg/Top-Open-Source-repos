# aws-samples/sample-agent-platform-with-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-platform-with-agentcore](https://github.com/aws-samples/sample-agent-platform-with-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-platform-with-agentcore/blob/main/README.md)
- README blob SHA: 5b588c1f0fc8809e4f1fae06c62ab67081d23611
- README bytes captured: 34785
- README truncated at capture limit: False
- Repository ID: 1307195678
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Internal agent platform on Amazon Bedrock AgentCore: interactive Claude Code cloud workspaces + headless agent kernels behind one portal, with publishing, scheduling, channels, memory, evals and governance

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:44:47+00:00

### Short excerpt (up to 300 words)

> Two Terraform roots, applied Decision 3, workspace file AWS account with Amazon See CONTRIBUTING.md for how

### README headings

- Agent Platform with Amazon Bedrock AgentCore
- Design decisions
- 1. The signed-in user's identity decides what tools may do
- 2. A private front door for workloads, separate from the console
- 3. The LLM proxy key never enters a runtime
- 4. Every invocation goes through one governed pipeline
- 5. Workflow scripts from the laptop run as governed cloud pipelines
- 6. Runtime platform version is chosen per workload
- 7. A one-shot sandbox stays one-shot
- One fact behind three of these decisions
- What's inside
- Prerequisites
- Quick start
- 1. Provision network + platform resources
- 2. Model backend. Pick one (docs/deployment.md §2):
- - agentcore_gateway: create the AgentCore Gateway + LiteLLM inference
- target and the per-session caller role (Option A2). No key on this side;
- set enable_gateway_vpce = true to keep runtime -> gateway on PrivateLink.
- - litellm via llm-edge: enable_llm_edge = true and store the key, which is
- readable only by llm-edge and never enters a kernel container:
- - Bedrock direct: nothing to store.
- 3. Build & push the images (ARM64; PLATFORM_NAME_SUFFIX=<name_suffix> if you set one)
- 4. (llm-edge only) allow-list the NAT EIP on your LLM gateway. Then create the
- EKS cluster, the portal's edges and the facts document the workloads read
- 5. The workloads: AgentCore runtimes (VPC mode, fixed egress IP), backend + entry
- Deployments, scheduler Lambda. Same aws_region / name_suffix, the image tag of step 3
- Adapting this sample
- Roadmap
- Security
- Static-analysis suppressions

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> Two Terraform roots, applied

### Architecture and design: Design decisions

> Decision 3, workspace file

### Technology and requirements: Prerequisites

> AWS account with Amazon

### Limitations and security: Security

> See CONTRIBUTING.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,831,742 |
| HCL | 613,756 |
| TypeScript | 429,869 |
| Shell | 252,214 |
| JavaScript | 71,091 |
| Smarty | 24,388 |
| Dockerfile | 15,708 |
| CSS | 951 |
| Go Template | 330 |
| HTML | 301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: PyJWT, PyYAML, boto3, croniter, fastapi, pydantic, pydantic-settings, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, @xterm/addon-fit, @xterm/addon-web-links, @xterm/xterm, autoprefixer, lucide-react, postcss, react, react-dom, react-router, recharts, tailwindcss, typescript, vite
- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- demo/local-kernel-tryout/requirements.txt (capture: captured) — dependency clues: boto3, websockets
- runtimes/agent-sdk-kernel/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 34
- Forks at capture: 11
- Last updated: 2026-11-18T16:17:07Z
- Last pushed: 2026-12-01T02:53:14Z
- Topics: agent-platform, agents, amazon-bedrock, aws, bedrock-agentcore, cdk, claude, claude-agent-sdk, claude-code, mcp

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-platform-with-agentcore)
- [README](https://github.com/aws-samples/sample-agent-platform-with-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-platform-with-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-agent-platform-with-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
