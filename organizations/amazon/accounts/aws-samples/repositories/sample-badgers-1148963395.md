# aws-samples/sample-badgers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-badgers](https://github.com/aws-samples/sample-badgers)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-badgers/blob/main/README.md)
- README blob SHA: 5a4f30bd6e550c6d999663f20a594d8428164751
- README bytes captured: 46650
- README truncated at capture limit: False
- Repository ID: 1148963395
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Vision-aware document analysis on Amazon Bedrock AgentCore. BADGERS routes PDFs, Office files, images, and handwritten records through selective OCR and AI specialists to produce auditable, accessibility-oriented structured outputs.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:23:12+00:00

### Short excerpt (up to 300 words)

> ./deploy.sh That is the ┌─────────────────────────────────────────────────────────────────────────────┐ │ AgentCore Runtime ☁️ AWS CLI configured

### README headings

- 🦡 BADGERS v5.0.4 as of November 2026
- Release channels
- 🤔 Why BADGERS?
- 📸 Screenshots
- Testing tabs
- Report Viewer
- Targeted Region Inspection
- Deployment CLI
- ⚙️ How It Works
- 🛠️ Tech Stack
- 📐 Schema & Vocabulary
- 🔬 Specialists
- 🚀 Deployment
- Prerequisites
- Quick Start
- Deployment Identity
- Cleanup
- 📁 Project Structure
- 🔍 Technical Deep Dive
- 📦 Lambda Layers
- 🔬 How an Specialist Works
- Lambda handler (simplified)
- 📜 Prompting System
- ⚙️ Configuration System
- ⚡ Dynamic Token Estimation
- 📊 Inference Profiles for Cost Tracking
- ➕ Adding a New Specialist
- 🔧 Troubleshooting
- Service Control Policy (SCP) Blocks Cross-Region Inference
- Marketplace Subscription Error on First Invocation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> ./deploy.sh That is the

### Architecture and design: ⚙️ How It Works

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ AgentCore Runtime

### Technology and requirements: Prerequisites

> ☁️ AWS CLI configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,083,402 |
| JavaScript | 310,893 |
| Shell | 216,591 |
| CSS | 25,505 |
| Dockerfile | 4,245 |
| HTML | 755 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, bedrock-agentcore, boto3, botocore, cdk-nag, constructs, defusedxml, mcp, mypy, opencv-python, pdf2image, pikepdf, pillow, pydantic, pylint, pymupdf, pytest, strands-agents, urllib3
- ui/Dockerfile (capture: captured)
- ui/package.json (capture: captured) — dependency clues: @assistant-ui/core, @assistant-ui/react, @assistant-ui/store, @assistant-ui/tap, @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-ssm, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @smithy/protocol-http, @smithy/signature-v4, @vitejs/plugin-react, concurrently, cors, express, express-rate-limit, highlight.js
- deployment/lambdas/requirements.txt (capture: captured) — dependency clues: boto3, botocore, defusedxml, numpy, pdf2image, pillow
- deployment/runtime/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, mcp, strands-agents
- deployment/lambdas/containers/image_enhancer/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 18
- Forks at capture: 1
- Last updated: 2026-11-05T16:16:41Z
- Last pushed: 2026-12-03T16:10:52Z
- Topics: agentcore, agentcore-sdk, agentic-ai, agentic-workflow, amazon-nova, badgers, cdk, claude, composable-prompts, document-extraction, document-intelligence, document-vision, full-text-extraction, gestalt, prompt-engineering, strands-agent-sdk, strands-agents, vision-models

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-badgers)
- [README](https://github.com/aws-samples/sample-badgers/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-badgers/issues)
- [Releases](https://github.com/aws-samples/sample-badgers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
