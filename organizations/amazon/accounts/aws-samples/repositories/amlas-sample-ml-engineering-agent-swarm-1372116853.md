# aws-samples/AMLAS--sample-ml-engineering-agent-swarm

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/AMLAS--sample-ml-engineering-agent-swarm](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm/blob/main/README.md)
- README blob SHA: 68897351c682f459fb5cfbdaab303a6bcd003126
- README bytes captured: 109349
- README truncated at capture limit: False
- Repository ID: 1372116853
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Spec-driven agent swarm using Strands + AgentCore with a ClaudeCode-Like UX for Machine Learning & Data Engineering lifecycle. Provides surface control over Sagemaker, Data wrangler, & many other AWS services in the ML lifecycle. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:28:44+00:00

### Short excerpt (up to 300 words)

> The capability group is the project environment, creates ┌──────────────────────────────────────────────────────────────────────────────┐ │ SURFACES (thin Start with a repository Please **do not** open

### README headings

- Agentic ML Engineering
- Table of Contents
- 🎯 What this is
- 🏗️ Architecture — the two planes + the seam
- 🧩 Feature & capability catalog
- The 25 backend ports
- The 21 opinionated flows
- The 7 Leads + the swarm
- Data-quality / imputation / synthetic-data engine
- 🚀 Quickstart
- ⚙️ Configuration
- `.agenticml.yaml` — project memory
- `.env` layers — credentials & selectors
- The SSM `/amlas` config model
- Offline (local, no AWS) — forces every auto resolution to the local adapter:
- Managed (real AWS) — flip individual ports to their managed adapter:
- 📖 Usage / user guide
- 1. Interactive chat / TUI
- 2. CLI (`amlas`)
- 3. Headless mode + Plan Mode + session resume (`capability`)
- Discover every registered capability (id · gated · runnable · milestone):
- Plan-Mode preview (read-only; provisions nothing):
- Run through the funnel (gated flows prompt for approval):
- HEADLESS print-mode: non-interactive, JSON out. A gated flow is DENIED unless
- allowlisted via --allow (capped by --max-budget) or --bypass:
- Resume a prior session / resolve an @-mention:
- 4. Python API
- Discover + run capabilities through the shared funnel
- The flow registry directly
- Resolve a port → adapter through the registry (the seam)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: 3. Headless mode + Plan Mode + session resume (`capability`)

> The capability group is

### Getting started and usage: 🚀 Quickstart

> the project environment, creates

### Architecture and design: 🏗️ Architecture — the two planes + the seam

> ┌──────────────────────────────────────────────────────────────────────────────┐ │ SURFACES (thin

### Technology and requirements: Installation prerequisites and host preparation

> Start with a repository

### Limitations and security: 🔐 Security

> Please **do not** open

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 12,306,311 |
| Rust | 254,504 |
| Shell | 158,903 |
| CSS | 8,262 |
| Dockerfile | 2,470 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: anyio, aws-cdk-lib, bandit, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, cdk-nag, click, constructs, cryptography, cyclonedx-bom, defusedxml, detect-secrets, fsspec, gitpython, httpx, idna, imbalanced-learn, lightgbm
- processing_bootstrap/Cargo.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-22T11:44:19Z
- Last pushed: 2026-12-03T23:00:59Z
- Topics: agents, aws, data-science, genai, machine-learning, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm)
- [README](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm/blob/main/README.md)
- [Issues](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm/issues)
- [Releases](https://github.com/aws-samples/AMLAS--sample-ml-engineering-agent-swarm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
