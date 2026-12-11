# aws-samples/sample-spatial-simulation-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-spatial-simulation-agentcore](https://github.com/aws-samples/sample-spatial-simulation-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-spatial-simulation-agentcore/blob/main/README.md)
- README blob SHA: f6780afb8fb4a0aff7d9f4ca4fc830af71df5d3f
- README bytes captured: 10531
- README truncated at capture limit: False
- Repository ID: 1220377072
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:12:27+00:00

### Short excerpt (up to 300 words)

> uv sync **AgentCore Runtime** - Simulation **Python 3.12+** and uv This project is a

### README headings

- Spatial Simulation Agentcore
- Architecture
- Security Hardening
- Prerequisites
- Available Scenarios
- Differences from Canonical Implementations
- Quick Start
- 1. Install all workspace dependencies
- 2. Deploy infrastructure (writes cdk-outputs.json to repo root)
- 3. Run a simulation (sugarscape or predator_prey)
- 4. Fetch results and generate an animation
- 5. Tear down infrastructure when finished
- Directory Layout
- CLI Command Reference
- `geosim deploy`
- `geosim destroy`
- `geosim test`
- `geosim run`
- Run sugarscape
- Run predator-prey
- `geosim analyze`
- `geosim viz render`
- `geosim viz render-batch`
- `geosim viz animate`
- How It Works
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install all workspace dependencies

> uv sync

### Architecture and design: Architecture

> **AgentCore Runtime** - Simulation

### Technology and requirements: Prerequisites

> **Python 3.12+** and uv

### Limitations and security: Security Hardening

> This project is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 292,315 |
| TypeScript | 15,830 |
| Dockerfile | 1,982 |
| JavaScript | 595 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: geosim-cli, geosim-runner, geosim-shared, geosim-world-server
- packages/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- packages/agentcore/cli/pyproject.toml (capture: captured) — dependency clues: boto3, botocore, click, geosim-shared, imageio, imageio-ffmpeg, loguru, matplotlib, numpy, pillow, pytest, ruff, tqdm
- packages/agentcore/runner/Dockerfile (capture: captured)
- packages/agentcore/runner/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, geosim-shared, loguru, mcp-proxy-for-aws, orjson, pydantic-settings, pytest, ruff, strands-agents
- packages/agentcore/shared/pyproject.toml (capture: captured) — dependency clues: boto3, jinja2, loguru, pydantic, pydantic-settings, pytest, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-04-27T15:48:38Z
- Last pushed: 2026-07-22T16:37:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-spatial-simulation-agentcore)
- [README](https://github.com/aws-samples/sample-spatial-simulation-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-spatial-simulation-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-spatial-simulation-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
