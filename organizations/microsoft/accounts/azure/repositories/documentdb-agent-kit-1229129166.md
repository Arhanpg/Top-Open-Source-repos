# Azure/documentdb-agent-kit

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/documentdb-agent-kit](https://github.com/Azure/documentdb-agent-kit)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/documentdb-agent-kit/blob/main/README.md)
- README blob SHA: 03580d451cc874e2c48d644f32933f6c7ade8e70
- README bytes captured: 10041
- README truncated at capture limit: False
- Repository ID: 1229129166
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agent Skills pack for Azure DocumentDB (MongoDB compatibility) - vector search, full-text search, query optimization, connection tuning, local deployment, security, HA, and MCP setup.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T12:56:10+00:00

### Short excerpt (up to 300 words)

> Read tools are enabled Beyond the text skills, Works with Claude Code,

### README headings

- documentdb-agent-kit
- Diagnostic Toolbox — Quickstart
- The tools (`scripts/`)
- Quickstart
- 0. start a local DocumentDB container (choose any password; the scripts read it)
- 1. seed demo data
- 2. diagnose (read-only; add --json for machine output)
- 3. or ask in natural language — the router picks the tool (no LLM, no container)
- Repo Structure
- Installation
- Skills-only (any agent)
- Configuration
- Microsoft Entra / OIDC (recommended)
- Local / sandbox SCRAM
- Tool capability gates
- Compatibility
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Tool capability gates

> Read tools are enabled

### Getting started and usage: Diagnostic Toolbox — Quickstart

> Beyond the text skills,

### Limitations and security: Compatibility

> Works with Claude Code,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 334,671 |
| Shell | 183,283 |
| JavaScript | 101,447 |
| PowerShell | 27,121 |
| Dockerfile | 9,194 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- compat/package.json (capture: captured) — dependency clues: mongodb
- evals/package.json (capture: captured) — dependency clues: @microsoft/vally-cli
- testing/requirements.txt (capture: captured) — dependency clues: pymongo, pytest, pytest-timeout, pyyaml
- scenarios/ecommerce-advanced/package.json (capture: captured) — dependency clues: mongodb
- benchmarks/documentdb-sdk-skills/controls/naive-python/requirements.txt (capture: captured) — dependency clues: fastapi, pydantic, pymongo, uvicorn
- benchmarks/documentdb-sdk-skills/shared/base/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 7
- Forks at capture: 13
- Last updated: 2026-11-18T08:59:55Z
- Last pushed: 2026-12-04T23:12:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/documentdb-agent-kit)
- [README](https://github.com/Azure/documentdb-agent-kit/blob/main/README.md)
- [Issues](https://github.com/Azure/documentdb-agent-kit/issues)
- [Releases](https://github.com/Azure/documentdb-agent-kit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
