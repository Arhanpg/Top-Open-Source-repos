# aws-samples/sample-cloudops-multi-agent-system

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudops-multi-agent-system](https://github.com/aws-samples/sample-cloudops-multi-agent-system)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudops-multi-agent-system/blob/main/README.md)
- README blob SHA: 546bfe077349ff1944e26f1ad4b3df1e21e47068
- README bytes captured: 19577
- README truncated at capture limit: False
- Repository ID: 1264666096
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Hierarchical agent system for Org-wide CloudOps coverage — Health, FinOps, and network resilience in one interface.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:53:13+00:00

### Short excerpt (up to 300 words)

> Three layers: **Supervisor** receives AWS CLI, Terraform, Finch This sample includes foundational

### README headings

- CloudOps Multi-Agent System
- Architecture
- What's included
- Deployment topologies
- Quick start
- Prerequisites
- First-time deploy (one command)
- Day-to-day
- Deployment options
- Modes
- Selective deployment
- Health events — optional org-wide view
- Reconfiguring
- Testing
- Teardown
- Project structure
- Makefile targets
- Environment configuration
- Documentation
- Skills (Claude Code / Kiro)
- How to use skills
- Connecting the MCP gateway to your IDE
- 1. Deploy the gateway + Lambda tools only (no agents, no frontend)
- 2. Get the gateway endpoint
- 3. Add to your IDE's MCP config
- Claude Code: .mcp.json at project root
- Kiro: Settings → MCP Servers
- Security Hardening for Production
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Three layers: **Supervisor** receives

### Technology and requirements: Prerequisites

> AWS CLI, Terraform, Finch

### Limitations and security: Security Hardening for Production

> This sample includes foundational

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,055,119 |
| TypeScript | 1,083,203 |
| Shell | 216,449 |
| HCL | 215,715 |
| Makefile | 16,020 |
| CSS | 15,564 |
| JavaScript | 9,858 |
| HTML | 5,702 |
| Dockerfile | 5,610 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, hypothesis, mcp, moto, pytest, pytest-asyncio, strands-agents, strands-agents-tools, streamlit
- src/frontend/package.json (capture: captured) — dependency clues: @assistant-ui/react, @tailwindcss/postcss, @types/node, @types/react, @types/react-dom, @types/uuid, @xyflow/react, class-variance-authority, clsx, driver.js, html-to-image, lucide-react, motion, next, postcss, react, react-dom, react-markdown, recharts, remark-gfm
- src/agents/frontend/Dockerfile (capture: captured)
- src/agents/frontend/requirements.txt (capture: captured) — dependency clues: ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, strands-agents, strands-agents-tools, uvicorn
- src/agents/orchestrator/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 16
- Forks at capture: 8
- Last updated: 2026-12-04T13:22:20Z
- Last pushed: 2026-11-19T05:50:47Z
- Topics: agentcore, cloudops

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudops-multi-agent-system)
- [README](https://github.com/aws-samples/sample-cloudops-multi-agent-system/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudops-multi-agent-system/issues)
- [Releases](https://github.com/aws-samples/sample-cloudops-multi-agent-system/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
