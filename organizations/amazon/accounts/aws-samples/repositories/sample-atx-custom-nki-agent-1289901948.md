# aws-samples/sample-ATX-custom-NKI-Agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ATX-custom-NKI-Agent](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent/blob/main/README.md)
- README blob SHA: 21b7a61443eb8e9d71b09387cdbb2a287dd3cd4c
- README bytes captured: 19819
- README truncated at capture limit: False
- Repository ID: 1289901948
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Custom AWS Transform agent that migrates PyTorch/Triton kernels to AWS Trainium NKI (@nki.jit) and compiles, numerically verifies, and profiles every candidate on a real Trainium device before opening a PR.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:50:48+00:00

### Short excerpt (up to 300 words)

> The agent is one One MCP server is An AWS account with See CONTRIBUTING for more

### README headings

- ATX Custom NKI Agent
- Demo
- Why a loop, not just a model
- Architecture
- Pluggable model backends
- Repository layout
- The seven MCP tools
- Prerequisites
- Install (end users)
- Deploy the full stack
- calling the script directly instead of via make — identical behavior:
- First time only — registers the runtime resource in agentcore.json (this
- file is gitignored on purpose; agentcore create/deploy alone does not
- populate it for a bring-your-own-code agent). Call the binary by its full
- path, not a bare `agentcore` — node_modules/.bin/ only exists under cdk/,
- one level below the project root this must run from:
- from infrastructure/reward_server_cdk (where step 2 left you)
- Develop locally
- MCP server
- or, calling the pieces directly:
- End-to-end integration test
- Live smoke test against the deployed stack
- or, calling the script directly instead of via make — identical behavior:
- Reference
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install (end users)

> The agent is one

### Architecture and design: Architecture

> One MCP server is

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 454,112 |
| Shell | 83,447 |
| TypeScript | 50,286 |
| Makefile | 1,591 |
| JavaScript | 225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- mcp/pyproject.toml (capture: captured) — dependency clues: boto3, httpx, mcp, pydantic
- infrastructure/agentcore/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, pyyaml, strands-agents
- infrastructure/reward_server/requirements.txt (capture: captured) — dependency clues: flask, gunicorn
- infrastructure/reward_server_cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-09-24T18:17:06Z
- Last pushed: 2026-10-26T07:54:29Z
- Topics: amazon-bedrock-agentcore, aws-trainium, aws-transform, code-migration, gpu-to-trainium, kernel-optimization, llm-agent, mcp, neuron, nki, pytorch, triton

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent)
- [README](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent/issues)
- [Releases](https://github.com/aws-samples/sample-ATX-custom-NKI-Agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
