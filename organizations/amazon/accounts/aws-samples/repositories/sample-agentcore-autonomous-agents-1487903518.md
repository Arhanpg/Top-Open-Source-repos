# aws-samples/sample-agentcore-autonomous-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-autonomous-agents](https://github.com/aws-samples/sample-agentcore-autonomous-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-autonomous-agents/blob/main/README.md)
- README blob SHA: 886349a8a81987d138d549c869db7f78e34bcb8e
- README bytes captured: 26585
- README truncated at capture limit: False
- Repository ID: 1487903518
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code showing how to run autonomous coding agents (Claude Code, Codex, Kiro) as managed jobs on Amazon Bedrock AgentCore Runtime, with results delivered as GitHub pull requests.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T09:59:04+00:00

### Short excerpt (up to 300 words)

> ./scripts/build-dashboard.sh --install The diagram above is An AWS account, and See CONTRIBUTING for how

### README headings

- Amazon Bedrock AgentCore — Autonomous agents
- ...watches the job, prints the pull request URL when it finishes
- What this sample demonstrates — and what it isn't
- How it works
- Quick start
- 1. Prerequisites
- 2. Clone this repo
- 3. Deploy
- 4. Install the CLI
- 5. Connect GitHub
- 6. Run your first job
- 7. Optional: automatic pull request review
- Configuration options
- Running jobs
- Issue text is untrusted input: route it through env, never ${{ }} inside run:,
- or anyone who can open an issue can inject commands into the runner.
- One repository, three harnesses
- The dashboard
- What constrains an autonomous agent
- How harnesses plug in
- Operating limits
- Image sizes and pinning the harness CLIs
- in container/Dockerfile.{claude,codex,kiro}, or as --build-arg
- AWS documentation lookup (the docs-only MCP tier)
- Repository layout
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 4. Install the CLI

> ./scripts/build-dashboard.sh --install

### Architecture and design: How it works

> The diagram above is

### Technology and requirements: 1. Prerequisites

> An AWS account, and

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,538,561 |
| TypeScript | 74,023 |
| CSS | 13,612 |
| Shell | 4,905 |
| HTML | 1,189 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyJWT, aws-cdk-lib, aws-lambda-powertools, boto3, constructs, cryptography, fastapi, httpx, moto, mypy, pydantic, pytest, pytest-cov, responses, ruff
- cli/pyproject.toml (capture: captured) — dependency clues: PyJWT, PyYAML, boto3, cryptography, httpx, moto, mypy, pydantic, pytest, pytest-cov, respx, rich, ruff, typer
- container/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, pydantic, uvicorn
- web/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, typescript, vite
- lambdas/api/requirements.txt (capture: captured) — dependency clues: PyJWT, annotated-types, aws-lambda-powertools, aws-xray-sdk, cffi, cryptography, pycparser, pydantic, pydantic-core, typing-extensions, wrapt
- lambdas/broker/requirements.txt (capture: captured) — dependency clues: PyJWT, cffi, cryptography, pycparser

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-08T21:32:21Z
- Last pushed: 2026-12-18T00:49:28Z
- Topics: ai-agents, amazon-bedrock, amazon-bedrock-agentcore, autonomous-agents, aws, aws-cdk, claude-code, codex, coding-agents, kiro

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-autonomous-agents)
- [README](https://github.com/aws-samples/sample-agentcore-autonomous-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-autonomous-agents/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-autonomous-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
