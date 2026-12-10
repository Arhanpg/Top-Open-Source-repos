# aws-samples/sample-reconciliation-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-reconciliation-agent](https://github.com/aws-samples/sample-reconciliation-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-reconciliation-agent/blob/main/README.md)
- README blob SHA: 96fba4ca37d81c067dbe5a321dc466f4d9426c18
- README bytes captured: 92475
- README truncated at capture limit: False
- Repository ID: 1330296037
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:08:00+00:00

### Short excerpt (up to 300 words)

> You need a clone _Full interactive version: assets/Solution pip install -r agent-blueprint/recon-agent/requirements.txt See CONTRIBUTING for more

### README headings

- Reconciliation Workflow Agent
- Solution Architecture
- High-level architecture components
- Repository layout
- Tech stack
- Getting Started
- 1. Bootstrap the Terraform state bucket (once per account)
- 2. Create the two local config files
- 3. Deploy
- 4. Configure Okta OIDC app for sign-in
- 5. Point recon at the IDP document-processing state machine (if applicable)
- 6. Optional flips
- Harness instead of the runtime backend (instant A/B; flip back with agent_backend=runtime)
- Policy is ENFORCE by default; LOG_ONLY observes decisions without blocking
- 7. Run the tests
- Backend (repo root). The suite imports the same backend modules the agent container runs,
- so it needs the runtime requirements as well as the test-only ones.
- # 11 of the skips are in tests/integration/ — 10 need
- # RECON_GATEWAY_URL (+ dev-account creds), 1 also needs
- # EMAIL_CONFIRMATION_TOKEN. 4 are in tests/skills/, one
- # per skill that prescribes no required evidence steps,
- # and 6 in tests/input_corpus/, one per class that does
- # not configure both amount columns.
- Frontend (chatbot-app/frontend). `npm run build` is the gate that matters — it compiles
- every route, catching breakage both vitest and tsc miss.
- # 79 files, 1069 passed
- CI/CD
- Prerequisites & configuration
- Case lifecycle
- The Reconciliation Agent & pre-created skills

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> You need a clone

### Architecture and design: Solution Architecture

> _Full interactive version: assets/Solution

### Technology and requirements: so it needs the runtime requirements as well as the test-only ones.

> pip install -r agent-blueprint/recon-agent/requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 2,608,206 |
| Python | 1,945,426 |
| HCL | 564,413 |
| HTML | 83,672 |
| CSS | 24,735 |
| JavaScript | 17,078 |
| Shell | 10,154 |
| Dockerfile | 6,225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- agent-blueprint/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- backend/pyproject.toml (capture: captured) — dependency clues: PyYAML, boto3, moto, pydantic, pytest, ruff
- agent-blueprint/recon-agent/Dockerfile (capture: captured)
- agent-blueprint/recon-agent/requirements.txt (capture: captured) — dependency clues: PyYAML, anyio, aws-opentelemetry-distro, bedrock-agentcore, boto3, mcp, pydantic, strands-agents
- chatbot-app/frontend/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-12T00:48:08Z
- Last pushed: 2026-11-24T14:37:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-reconciliation-agent)
- [README](https://github.com/aws-samples/sample-reconciliation-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-reconciliation-agent/issues)
- [Releases](https://github.com/aws-samples/sample-reconciliation-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
