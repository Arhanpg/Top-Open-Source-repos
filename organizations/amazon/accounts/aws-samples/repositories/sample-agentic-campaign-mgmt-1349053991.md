# aws-samples/sample-agentic-campaign-mgmt

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-campaign-mgmt](https://github.com/aws-samples/sample-agentic-campaign-mgmt)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-campaign-mgmt/blob/main/README.md)
- README blob SHA: 337035996c0fa2558771083427900140968b4bed
- README bytes captured: 22715
- README truncated at capture limit: False
- Repository ID: 1349053991
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:57:34+00:00

### Short excerpt (up to 300 words)

> Built from patterns we This repo is structured This project deliberately combines Install these before starting:

### README headings

- Target Architecture
- Prerequisites
- Getting Started (3 Phases)
- Phase 1: Run the Prototype (no AWS needed)
- Install dependencies
- Start both servers (UI on :3000, API on :8000)
- Phase 2: Run the Real Agent (requires Bedrock access)
- Requires AWS credentials with Bedrock access (Claude Sonnet)
- ML unit tests (no AWS)
- Gateway handler dispatch (no AWS)
- Agent E2E: all 10 tools via live Bedrock (7 scenarios, ~90s)
- Phase 3: Deploy and Validate the Full Stack
- 1. Create the data/ symlink (deploy scripts read from repo root data/)
- Linux/macOS:
- Windows:
- 2. Build the SageMaker inference container in AWS CloudShell (one-time):
- Open CloudShell in us-west-2, paste and run:
- bash ml/sagemaker/build-inference-container.sh
- Copy the printed CUSTOM_IMAGE_URI for Step 1 below.
- 3. Set required environment variables:
- Lambda (packages handler + ML code)
- SageMaker endpoints (~5 min each; requires CUSTOM_IMAGE_URI)
- AgentCore Gateway (registers tools as MCP endpoints)
- Full 4-layer gateway test: local -> Lambda -> MCP -> full agent E2E
- Lambda + SageMaker inference pipeline
- Design Philosophy: Hybrid AI (GenAI + Traditional ML)
- What This Repo Contains
- How It Works: Prototype vs Production
- Production Architecture
- Agent Tool Invocation (What Happens on a Real Query)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Built from patterns we

### Getting started and usage: Getting Started (3 Phases)

> This repo is structured

### Architecture and design: Design Philosophy: Hybrid AI (GenAI + Traditional ML)

> This project deliberately combines

### Technology and requirements: Prerequisites

> Install these before starting:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 351,196 |
| TypeScript | 70,666 |
| Shell | 12,570 |
| Batchfile | 4,860 |
| CSS | 1,779 |
| HTML | 493 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aiohttp, bedrock-agentcore, cryptography, joblib, mcp, numpy, pandas, pillow, playwright, pydantic-settings, pyjwt, scikit-learn, soupsieve, starlette, strands-agents, strands-agents-tools, xgboost
- requirements.txt (capture: captured) — dependency clues: aiohttp, bedrock-agentcore, cryptography, joblib, mcp, numpy, pandas, pillow, pydantic-settings, pyjwt, scikit-learn, soupsieve, starlette, strands-agents, strands-agents-tools, xgboost
- ml/sagemaker/requirements.txt (capture: captured) — dependency clues: joblib, xgboost
- prototype-v1/api-server/package.json (capture: captured) — dependency clues: @types/cors, @types/express, @types/node, cors, dotenv, express, tsx, typescript
- prototype-v1/ui/package.json (capture: captured) — dependency clues: @tanstack/react-query, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, axios, clsx, date-fns, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, lucide-react, postcss, react, react-dom, react-router-dom, recharts, tailwindcss

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-29T00:07:27Z
- Last pushed: 2026-11-24T03:02:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-campaign-mgmt)
- [README](https://github.com/aws-samples/sample-agentic-campaign-mgmt/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-campaign-mgmt/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-campaign-mgmt/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
