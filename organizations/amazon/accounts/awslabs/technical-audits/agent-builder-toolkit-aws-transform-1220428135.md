# awslabs/agent-builder-toolkit-aws-transform

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agent-builder-toolkit-aws-transform
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:03:58+00:00

## Project purpose

Build custom agents for AWS Transform. The agent builder toolkit enables AWS Partners and customers to build agents tailored to their specific modernization needs that work within AWS Transform.

## Why this project is used

Build custom agents for AWS Transform. The agent builder toolkit enables AWS Partners and customers to build agents tailored to their specific modernization needs that work within AWS Transform.

## Core features

- **Agent scaffolding** — orchestrator and subagent templates with best practices: **Agent scaffolding** — orchestrator and subagent templates with best practices
  - Evidence: README.md#Capabilities
- **Citation-backed documentation search** — AWS Transform developer guide, SDK, and API specs: **Citation-backed documentation search** — AWS Transform developer guide, SDK, and API specs
  - Evidence: README.md#Capabilities
- **One-command deployment** — build container → push to ECR → deploy to Bedrock AgentCore → register with AWS Transform: **One-command deployment** — build container → push to ECR → deploy to Bedrock AgentCore → register with AWS Transform
  - Evidence: README.md#Capabilities
- **IAM role templates** — CloudFormation for required roles: **IAM role templates** — CloudFormation for required roles
  - Evidence: README.md#Capabilities
- **Cross-platform support** — Windows, macOS, and Linux: **Cross-platform support** — Windows, macOS, and Linux
  - Evidence: README.md#Capabilities

## Technology stack

- Languages: Python, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: anyio, boto3, botocore, claude-agent-sdk, jsonschema, mcp, pydantic, python-dotenv, pyyaml, rank-bm25, requests, snowballstemmer, structlog, trio
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: evaluation/src/cli.py, evaluation/src/eval_runner/cli.py, evaluation/src/eval_runner/execution/cli.py, evaluation/src/test_data_generator/cli.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/agent-builder-toolkit-aws-transform/blob/main/README.md
- README SHA: 14cd2090442c48a86068ea28df69c03ce86c6bc5
- Manifests: pyproject.toml, evaluation/pyproject.toml, evolution/pyproject.toml, packages/agentic-mcp-server/pyproject.toml, packages/mcp-client/pyproject.toml, packages/mcp-server/pyproject.toml
- Sampled source files: evaluation/src/cli.py, evaluation/src/eval_runner/cli.py, evaluation/src/eval_runner/execution/cli.py, evaluation/src/test_data_generator/cli.py
- Git tree state: captured
- Evidence fingerprint: 223a199fd0b7b86634d8df9732671be7754f56d5bfb10a0c70ee0c502fb57812

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
