# aws-samples/sample-voice-governance-devops-agent-nova-sonic

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-voice-governance-devops-agent-nova-sonic](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic/blob/main/README.md)
- README blob SHA: 2ead26b77ba4dce35b49e0e1481ca4979634e543
- README bytes captured: 51206
- README truncated at capture limit: False
- Repository ID: 1394787337
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Read-only voice diagnostics with Amazon Nova 2 Sonic and AWS DevOps Agent

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:31:22+00:00

### Short excerpt (up to 300 words)

> scripts/deploy.sh orchestrates the entire graph TB subgraph Browser These live outside the aws s3api put-bucket-policy --bucket

### README headings

- Nova Sonic Support Portal
- Contributors
- Architecture
- Repository layout
- Prerequisites
- VAPID key pair (Web Push)
- Deployment
- Quick Start: `scripts/deploy.sh`
- Whole flow end to end (pauses at each manual-approval gate for review):
- Non-interactive: approve each gate automatically after BuildAndPlan succeeds
- The project/environment/region can also come from the environment:
- Operator runbook: follow these steps in order
- 0. One-time account prerequisites (not done by `deploy.sh`)
- prints amazon.nova-2-sonic-v1:0
- Enforce TLS-only access (matches this stack's security posture):
- off ................ what this stack needs
- block-bidirectional | block-ingress ... will break the deploy (see below)
- Which VPCs/subnets are already exempt from the account's BPA mode:
- (a) Exclude the stack's VPC. A VPC exclusion automatically covers all of its subnets,
- which is what an internet-facing load balancer needs. Excluding only SOME of a
- load balancer's subnets leaves a partial, confusing posture. Max 50 per account.
- (b) Or turn the account/Region setting off.
- 1. Bootstrap the CI/CD foundation and generate the VAPID key
- 2. Write and commit the app-layer tfvars
- 3. Deploy the app layer (IaC pipeline)
- 3b. Associate this account with the Agent Space (required)
- 4. Build and deploy the backend image, then re-pin the image tag
- 5. Wire the frontend targets (two-phase) and deploy the frontend
- 6. Create your first engineer account
- prompts for a temporary password (12+ chars, all four character classes), read without echo

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start: `scripts/deploy.sh`

> scripts/deploy.sh orchestrates the entire

### Architecture and design: Architecture

> graph TB subgraph Browser

### Technology and requirements: 0. One-time account prerequisites (not done by `deploy.sh`)

> These live outside the

### Limitations and security: Enforce TLS-only access (matches this stack's security posture):

> aws s3api put-bucket-policy --bucket

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,016,596 |
| HCL | 316,853 |
| JavaScript | 298,488 |
| Shell | 74,158 |
| HTML | 10,403 |
| Dockerfile | 9,179 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @eslint/js, bootstrap, eslint, eslint-plugin-jsdoc, fast-check, globals, jsdom, vitest
- backend/notifier/pyproject.toml (capture: captured) — dependency clues: aioboto3, httpx, hypothesis, import-linter, interrogate, mypy, pytest, pytest-asyncio, pywebpush, ruff
- backend/voice_service/Dockerfile (capture: captured)
- backend/voice_service/pyproject.toml (capture: captured) — dependency clues: PyJWT, aioboto3, aws-credentials-http, aws-sdk-bedrock-runtime, fastapi, httpx, hypothesis, import-linter, interrogate, mypy, pytest, pytest-asyncio, ruff, uvicorn, websockets
- infrastructure/tests/requirements.txt (capture: captured) — dependency clues: pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-12T13:31:25Z
- Last pushed: 2026-11-24T10:11:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic)
- [README](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic/issues)
- [Releases](https://github.com/aws-samples/sample-voice-governance-devops-agent-nova-sonic/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
