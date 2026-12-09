# aws-samples/sample-genai-on-eks-starter-kit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-genai-on-eks-starter-kit](https://github.com/aws-samples/sample-genai-on-eks-starter-kit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-genai-on-eks-starter-kit/blob/main/README.md)
- README blob SHA: 1456dde5eba50b76208eec42703d87adaeb04edd
- README bytes captured: 15282
- README truncated at capture limit: False
- Repository ID: 1013558914
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A comprehensive toolkit for deploying production-ready Generative AI infrastructure on Amazon EKS. Includes pre-configured components for:  🚀 AI Gateway (LiteLLM) 🤖 LLM Serving (vLLM, SGLang, Ollama) 📊 Vector Databases, 🔍 Embedding Models (TEI) 📈 Observability (Langfuse, Phoenix) etc. Fast-track your GenAI deployment with Kubernetes

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:52:52+00:00

### Short excerpt (up to 300 words)

> ECR Pull Through Cache 1. Install components in You can install or Before you begin, ensure

### README headings

- GenAI on EKS Starter Kit
- Prerequisites
- Initial Setup
- Example:
- ✔ Enter value for REGION: us-west-2
- ✔ Enter value for EKS_CLUSTER_NAME: genai-on-eks
- ? Enter value for DOMAIN:
- Environment Setup
- Method 1: Quick Demo Setup
- Method 2: Interactive Setup
- Example:
- ✔ Select AI Gateway components to install: litellm
- ✔ Select LLM Model components to install: vllm
- ? Select Embedding Model components to install: (Press <space> to select, <a> to toggle all, <i> to invert selection, and <enter> to proceed)
- ❯◉ Text Embedding Inference (TEI)
- NVIDIA Dynamo Platform Setup
- Quick Start
- Components & Examples Management
- Install a Component/Example
- Examples:
- ./cli ai-gateway litellm install
- ./cli strands-agents calculator-agent install
- Uninstall a Component/Example
- Examples:
- ./cli ai-gateway litellm uninstall
- ./cli strands-agents calculator-agent uninstall
- LLM/Embedding Model Management
- Configure Models
- Example:
- ./cli llm-model vllm configure-models

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is ECR Pull Through Cache and should I enable it?

> ECR Pull Through Cache

### Getting started and usage: Quick Start

> 1. Install components in

### Architecture and design: Components & Examples Management

> You can install or

### Technology and requirements: Prerequisites

> Before you begin, ensure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 183,399 |
| HCL | 74,544 |
| Python | 67,842 |
| Shell | 23,235 |
| TypeScript | 15,492 |
| Dockerfile | 6,197 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: commander, dotenv, handlebars, inquirer, lodash, prettier, zx
- docs/requirements.txt (capture: captured) — dependency clues: cairosvg, mkdocs-material, mkdocs-minify-plugin, pillow
- builder/litellm/Dockerfile (capture: captured)
- components/llm-model/vllm-ray/Dockerfile (capture: captured)
- examples/agno/calculator-agent/Dockerfile (capture: captured)
- examples/agno/calculator-agent/requirements.txt (capture: captured) — dependency clues: SQLAlchemy, agno, boto3, fastapi, langfuse, mcp, openai, openlit, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 106
- Forks at capture: 65
- Last updated: 2026-12-03T11:43:28Z
- Last pushed: 2026-12-04T12:44:34Z
- Topics: agentic-ai, ai-agents, ai-engineering, ai-gateway, ai-platform, amazon-eks, aws, generative-ai, gpu-inference, kubernetes, langfuse, llm-inference, llm-serving, llmops, mcp-server, nvidia-dynamo, terraform, vector-database, vllm

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-genai-on-eks-starter-kit)
- [README](https://github.com/aws-samples/sample-genai-on-eks-starter-kit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-genai-on-eks-starter-kit/issues)
- [Releases](https://github.com/aws-samples/sample-genai-on-eks-starter-kit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
