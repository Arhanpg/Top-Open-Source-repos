# aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore/blob/main/README.md)
- README blob SHA: e7859c38304c6f8b704eedb0251af312f0278b96
- README bytes captured: 26608
- README truncated at capture limit: False
- Repository ID: 1270186926
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:30:48+00:00

### Short excerpt (up to 300 words)

> The agent runs as These scripts build the See CONTRIBUTING for more

### README headings

- Eval-First: Enterprise Agents with Amazon Bedrock AgentCore
- Table of contents
- 1. What this builds — and why
- `thelma_eval/` — single-turn RAG quality (THELMA)
- `mtg_eval/` — multi-turn goal success (Mind the Goal)
- 2. Architecture at a glance
- 3. The eval-first loop (ADLC)
- 4. How this maps to the eval-first methodology
- 5. Prerequisites
- Tools
- IAM permissions
- Region
- 6. Execution order at a glance
- 7. Step-by-step
- Step 1 — `00-setup.sh`  ·  _Phase 0_
- Step 2 — `00-deploy-infra.sh`  ·  _Phase 0 — required_
- Step 3 — `01-create-kb.sh`  ·  _Phase 0_
- Step 4 — `02-create-gateway.sh`  ·  _Phase 2_
- Step 5 — `03-configure-skills.sh`  ·  _Phase 2_
- Step 6 — `04-deploy.sh`  ·  _Phase 2_
- Step 7 — `05-setup-memory.sh`  ·  _Phase 2_
- Step 8 — `06-test-conversation.sh`  ·  _Phase 3_
- Step 9 — `07-setup-eval-env.sh`  ·  _Phase 4 pre_
- Step 10 — `06-test-conversation.sh` *(run again)*  ·  _Phase 4_
- Step 11 — `08-create-evaluators.sh`  ·  _Phase 4_
- Step 12 — `09-run-eval.sh`  ·  _Phase 4_
- Step 13 — `10-optimize-prompt.sh`  ·  _Phase 5_
- 8. Optional labs
- `11-cost-latency.sh` — operational metrics (cost & latency)  ·  _Phase 6_
- Optional lab A — `12-compare-models.sh` (multi-model comparison)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: 2. Architecture at a glance

> The agent runs as

### Technology and requirements: 5. Prerequisites

> These scripts build the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 152,610 |
| Shell | 110,863 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- evaluators/mtg_eval/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, numpy, requests
- evaluators/thelma_eval/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, numpy, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 47
- Forks at capture: 8
- Last updated: 2026-11-29T14:05:00Z
- Last pushed: 2026-06-25T13:43:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore)
- [README](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-eval-first-building-enterprise-agents-with-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
