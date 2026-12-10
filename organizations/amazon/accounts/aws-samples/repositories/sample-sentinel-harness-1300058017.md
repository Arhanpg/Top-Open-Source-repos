# aws-samples/sample-sentinel-harness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sentinel-harness](https://github.com/aws-samples/sample-sentinel-harness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sentinel-harness/blob/main/README.md)
- README blob SHA: 33448296a8caf3f68af66740261563455a88229a
- README bytes captured: 38822
- README truncated at capture limit: False
- Repository ID: 1300058017
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Production security-operations agents built as configuration on Amazon Bedrock AgentCore — a harness for defining, testing, and running SecOps agents.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:18:25+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-sentinel-harness && Callers authenticate via OAuth/JWT

### README headings

- sentinel-harness
- Why
- 🏛 Architecture
- ✅ Live-validated on AWS
- 📊 Status: validated / designed / missing
- 🚀 Quickstart
- offline tests need no AWS (hermetic; the property tests require hypothesis)
- configure for live runs (12-factor — nothing hardcoded)
- run a live-validated scenario (creates harnesses, invokes, writes evidence/)
- 🛡 Detection-engineering suite (deterministic, offline, LLM-free)
- 🤖 MCP Server — connect any AI agent
- 🔬 Scenarios & evidence
- 🧭 Design principles
- 🧩 Extending
- 🗺 Roadmap
- 📚 Documentation map
- 🎬 Explainer deck (client-facing)
- 📁 Repo layout
- 🔐 Safety & scope
- 🤝 Contributing
- 📄 License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 🚀 Quickstart

> git clone https://github.com/aws-samples/sample-sentinel-harness &&

### Architecture and design: 🏛 Architecture

> Callers authenticate via OAuth/JWT

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,070,166 |
| TypeScript | 125,292 |
| HCL | 43,164 |
| HTML | 30,613 |
| Shell | 28,471 |
| JavaScript | 16,591 |
| Dockerfile | 11,474 |
| Makefile | 7,979 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: anyio, boto3, botocore, coverage, hypothesis, mcp, pytest, pytest-anyio, pytest-randomly, pyyaml, tomli
- requirements.txt (capture: captured) — dependency clues: boto3, botocore, pyyaml
- iac-cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- longrunning/bas-runner/Dockerfile (capture: captured)
- longrunning/bas-runner/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, sentinel-harness

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-09-22T22:54:45Z
- Last pushed: 2026-11-03T02:52:21Z
- Topics: ai-agents, amazon-bedrock, aws, bedrock-agentcore, python, sample-code, secops, security

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sentinel-harness)
- [README](https://github.com/aws-samples/sample-sentinel-harness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sentinel-harness/issues)
- [Releases](https://github.com/aws-samples/sample-sentinel-harness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
