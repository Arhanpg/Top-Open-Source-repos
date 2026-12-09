# aws-samples/sample-huggingface-sagemaker-neuron-claude-skill

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-huggingface-sagemaker-neuron-claude-skill](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill/blob/main/README.md)
- README blob SHA: e2462853be4fe66d54c4e286c1b022a809d96815
- README bytes captured: 18111
- README truncated at capture limit: False
- Repository ID: 1310560656
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:33:39+00:00

### Short excerpt (up to 300 words)

> This project provides Anthropic/Claude curl -fsSL https://claude.ai/install.sh -o ┌──────────────────────────────────────────────────┐ │ Claude Code All S3 buckets used No hardcoded container image

### README headings

- Claude Skill: Fine-tuning and Deploying Hugging Face Models on AWS Neuron
- Architecture
- What It Does
- MCP Tools (11)
- Deployment & Inference
- Training
- Endpoint Management
- Recommendation
- Workflow
- Demo Flow
- Sample Queries
- Setup
- 1. Install Claude Code CLI
- Download and inspect the installer
- 2. Configure Claude Code for Amazon Bedrock
- 3. Configure MCP Servers
- 4. Launch Claude Code
- 5. Verify
- Gradio Demo
- Reference docs
- Structure
- Security
- Shared Responsibility Model
- Built-in Security Controls
- IAM Permissions
- S3 Security Requirements
- Encryption
- Service-Specific Security
- Third-Party Dependencies
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> This project provides Anthropic/Claude

### Getting started and usage: Download and inspect the installer

> curl -fsSL https://claude.ai/install.sh -o

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────┐ │ Claude Code

### Technology and requirements: S3 Security Requirements

> All S3 buckets used

### Limitations and security: Built-in Security Controls

> No hardcoded container image

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 46,278 |
| Shell | 313 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- demo/requirements.txt (capture: captured) — dependency clues: boto3, gradio
- mcp/sagemaker-neuron-server/pyproject.toml (capture: captured) — dependency clues: boto3, mcp, pytest, pytest-asyncio, sagemaker
- mcp/sagemaker-neuron-server/sagemaker_neuron_server/scripts/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-20T05:12:42Z
- Last pushed: 2026-11-23T04:15:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill)
- [README](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill/issues)
- [Releases](https://github.com/aws-samples/sample-huggingface-sagemaker-neuron-claude-skill/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
