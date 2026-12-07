# awslabs/agentcore-rl-toolkit

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agentcore-rl-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:51:13+00:00

## Project purpose

**Scalable, Composable Reinforcement Learning for Real-World Agents.**

## Why this project is used

Scalable, Composable Reinforcement Learning for Real-World Agents with Bedrock AgentCore.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @astrojs/starlight, agentcore-rl-toolkit, astro, beautifulsoup4, bedrock-agentcore, biopython, duckdb, graphql-core, jsonschema, pandas, pyarrow, requests, sharp
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agentcore_rl_toolkit/app.py, src/agentcore_rl_toolkit/rollout_gateway/server.py, src/agentcore_rl_toolkit/runtime/app.py, sandboxd/main.go

## Setup and usage

- ⚡ Getting Started: The core SDK supports Python 3.11+. Training environments such as Megatron and
- ⚡ Getting Started: the SkyRL service require Python 3.12; follow their setup guides.
- ⚡ Getting Started: Install the core SDK:
- ⚡ Getting Started: pip install 'agentcore-rl-toolkit[core]'
- ⚡ Getting Started: Or use uv add 'agentcore-rl-toolkit[core]'. The core SDK includes agent apps and
- ⚡ Getting Started: rollout clients. See the
- ⚡ Getting Started: for component-specific dependencies and the deployment CLI.
- ⚡ Getting Started: 1. **Start with an agent.** Try the math agent

## Limitations and caveats

- Security: See security issue notifications.

## Evidence and provenance

- README: https://github.com/awslabs/agentcore-rl-toolkit/blob/main/README.md
- README SHA: 8aa909dc920c0625ca2e574b1e85436e0ebcd50c
- Manifests: pyproject.toml, sandboxd/go.mod, docs/site/package.json, examples/biomni_research_agent/Dockerfile, examples/biomni_research_agent/pyproject.toml, examples/openhands_swe_agent/Dockerfile
- Sampled source files: src/agentcore_rl_toolkit/app.py, src/agentcore_rl_toolkit/rollout_gateway/server.py, src/agentcore_rl_toolkit/runtime/app.py, sandboxd/main.go
- Git tree state: captured
- Evidence fingerprint: 8cbff445309162736ec839fc312896c05d09036ffa13dabed783e7c8e4262d80

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
