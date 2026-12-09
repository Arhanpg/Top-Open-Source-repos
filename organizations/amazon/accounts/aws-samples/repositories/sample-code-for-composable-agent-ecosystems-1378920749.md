# aws-samples/sample-code-for-composable-agent-ecosystems

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-composable-agent-ecosystems](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems/blob/main/README.md)
- README blob SHA: 418f3771e6fb13af8cdb57de32f20e98be636729
- README bytes captured: 17024
- README truncated at capture limit: False
- Repository ID: 1378920749
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Composable platform for building multi-agent workflows on AWS — declare agent ecosystems in YAML, deploy with Terraform and Bedrock AgentCore.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:03:13+00:00

### Short excerpt (up to 300 words)

> Compiled to AWS Step The frontend talks to **Terraform** ≥ 1.11 (S3-native For a platform aimed

### README headings

- An ecosystem is just YAML
- How it works
- Core concepts
- Why Tessera
- Use cases
- Security posture
- Repository layout
- Prerequisites
- Deploy Tessera
- 1. Authenticate + configure
- then set region = "..." in infra/environments/<env>/terraform.tfvars
- 2. One-time: create the Terraform state bucket
- 3. Store the web-search API key (enable_websearch = true by default).
- Get a free key from https://app.tavily.com/ :
- 4. Package the Lambdas, then apply Terraform
- 5. Deploy the AgentCore runtime, then re-apply to wire its ARN
- 6. Publish the frontend, seed content, create the first admin
- First run
- Where to go next
- Use Tessera
- Understand the platform
- Deploy & operate (in-repo docs)
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Compiled to AWS Step

### Architecture and design: How it works

> The frontend talks to

### Technology and requirements: Prerequisites

> **Terraform** ≥ 1.11 (S3-native

### Limitations and security: Security posture

> For a platform aimed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,304,105 |
| TypeScript | 1,141,782 |
| HCL | 380,174 |
| HTML | 95,199 |
| Shell | 59,948 |
| CSS | 12,440 |
| MDX | 10,705 |
| Makefile | 5,878 |
| JavaScript | 4,319 |
| Dockerfile | 2,119 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- docusaurus/package.json (capture: captured) — dependency clues: @docusaurus/core, @docusaurus/module-type-aliases, @docusaurus/preset-classic, @docusaurus/theme-mermaid, @docusaurus/tsconfig, @docusaurus/types, @mdx-js/react, clsx, prism-react-renderer, react, react-dom, typescript
- app/agent/Dockerfile (capture: captured)
- app/agent/pyproject.toml (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, aws-opentelemetry-distro, bedrock-agentcore, fastapi, httpx, mcp, playwright, strands-agents, strands-agents-tools, uvicorn
- app/frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @babel/runtime, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @excalidraw/excalidraw, @tailwindcss/typography, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @vitejs/plugin-react, autoprefixer, aws-amplify, bedrock-agentcore, jsdom, lucide-react, next, postcss, prop-types
- app/tests/requirements.txt (capture: captured) — dependency clues: boto3, jmespath, jsonschema, moto, pytest, pytest-asyncio, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-30T23:44:12Z
- Last pushed: 2026-12-05T22:55:32Z
- Topics: agentic-ai, ai-agents, amazon-bedrock, aws, bedrock-agentcore, generative-ai, multi-agent, step-functions, terraform, yaml

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems)
- [README](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-composable-agent-ecosystems/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
