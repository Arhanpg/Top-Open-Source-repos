# aws-samples/sample-agentic-data-governance

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-data-governance](https://github.com/aws-samples/sample-agentic-data-governance)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-data-governance/blob/main/README.md)
- README blob SHA: 2c29cbfeee7b0533bacb9eb47fd5770c18e5bcf7
- README bytes captured: 13935
- README truncated at capture limit: False
- Repository ID: 1295081250
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A runnable demonstration that data-agent accuracy comes from governance context, not the agent loop — measured with a four-level ablation ladder on the BIRD benchmark.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:04:46+00:00

### Short excerpt (up to 300 words)

> Prerequisites: Python 3.10+, curl, See CONTRIBUTING for more

### README headings

- Agentic Data Governance — the context ladder
- Headline results
- What the governance actually does — one question, four levels
- L0 → L1: write the convention down
- L2: compile the convention into a callable metric
- L3: distill diagnosed failures into skills
- How the pipeline works
- Stage 1 — Data setup (`scripts/setup_data.sh`, run once)
- Stage 2 — The agent loop (`agent/run.py`, fixed at every level)
- Stage 3 — Scoring and analysis
- Repository layout
- Quickstart
- 1. Download BIRD dev data (~330 MB) and build the eval set + knowledge files.
- Ends with a no-LLM self-check: every gold SQL executes and self-compares.
- 2. Configure auth (either path):
- or Amazon Bedrock:
- 3. Smoke run — 20 questions, two levels (~2 minutes, cents of spend):
- 4. Full ladder, one model (~170 questions x 4 levels):
- 5. Compare two models and emit the analysis JSON:
- Adapting this to your own data
- Separating the governance ceiling from benchmark noise
- no-LLM sanity: every gold SQL executes and EX self-compares
- the ablation on the clean set
- Notes and attribution
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> Prerequisites: Python 3.10+, curl,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 70,953 |
| Shell | 1,561 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyYAML, anthropic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-09T17:07:02Z
- Last pushed: 2026-07-09T10:53:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-data-governance)
- [README](https://github.com/aws-samples/sample-agentic-data-governance/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-data-governance/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-data-governance/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
