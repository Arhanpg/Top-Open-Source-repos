# aws-samples/sample-agent-cost-bench

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-cost-bench](https://github.com/aws-samples/sample-agent-cost-bench)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-cost-bench/blob/main/README.md)
- README blob SHA: 44b07e02986eec5384a46ceb582088576a2c9228
- README bytes captured: 59068
- README truncated at capture limit: False
- Repository ID: 1281593724
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Benchmark framework that measures cost, quality, and duration of coding agents across any AI Coding Assistant CLI, any model, and any use case — with pluggable verification and real-repo support.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:35:26+00:00

### Short excerpt (up to 300 words)

> git clone <repo link> **Python 3.10+** **The coding

### README headings

- agent-cost-bench
- What you can do
- Prerequisites
- Install
- Interactive runner (`run.sh`)
- Why use it
- Common flags
- Quick start
- Step 1: Copy an example config
- For CLI comparison (Kiro vs Claude Code vs Copilot vs Cursor vs Codex vs Devin):
- For model comparison (multiple models inside the Kiro CLI):
- Step 2: Set up authentication
- Antigravity: use `agy login`
- OpenCode: use `opencode auth login` (or the provider's own env var, e.g.
- GITHUB_TOKEN for github-copilot, ANTHROPIC_API_KEY / OPENAI_API_KEY)
- Devin: use `devin auth login` (no env-var equivalent)
- pi: reads its provider's own credentials (e.g. AWS credentials for
- amazon-bedrock, ANTHROPIC_API_KEY / OPENAI_API_KEY for those providers).
- Verify with: pi auth check --provider <name> --json
- Qoder: use `qoder login`
- Step 3: Configure pricing
- Pricing reference (verify before use)
- Token-level pricing (Cursor, Codex, and Devin)
- Cost source auto-detection
- cli-compare — same tasks, different CLIs
- Antigravity specifics
- Devin specifics
- pi specifics
- OpenCode specifics
- model-compare — same CLI, different models

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> git clone <repo link>

### Technology and requirements: Prerequisites

> **Python 3.10+** **The coding

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 947,557 |
| Shell | 70,160 |
| HTML | 28,172 |
| TypeScript | 9,000 |
| Java | 8,666 |
| C# | 7,103 |
| Dockerfile | 4,812 |
| HCL | 464 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: black, click, jinja2, mypy, pydantic, pytest, pytest-asyncio, python-dateutil, pyyaml, rich, ruff
- tasks/docker/dotnet/Dockerfile (capture: captured)
- tasks/docker/dotnet/warm.csproj (capture: captured)
- tasks/docker/helm/Dockerfile (capture: captured)
- tasks/docker/java/Dockerfile (capture: captured)
- tasks/docker/node/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 113
- Forks at capture: 34
- Last updated: 2026-12-03T23:47:42Z
- Last pushed: 2026-11-18T02:54:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-cost-bench)
- [README](https://github.com/aws-samples/sample-agent-cost-bench/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-cost-bench/issues)
- [Releases](https://github.com/aws-samples/sample-agent-cost-bench/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
