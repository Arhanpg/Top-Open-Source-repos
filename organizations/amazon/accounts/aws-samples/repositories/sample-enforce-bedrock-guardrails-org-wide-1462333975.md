# aws-samples/sample-enforce-bedrock-guardrails-org-wide

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-enforce-bedrock-guardrails-org-wide](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide/blob/main/README.md)
- README blob SHA: 8c807d50d0a137d35b9d111e96a33ce2cceb0dd5
- README bytes captured: 23155
- README truncated at capture limit: False
- Repository ID: 1462333975
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:22:49+00:00

### Short excerpt (up to 300 words)

> make install The diagram shows only See SECURITY.md for known

### README headings

- Guardrails at Organization Scale — Centralized Amazon Bedrock Guardrails Enforcement
- Architecture
- Layer 1 — Bedrock Organizations policy `(org plane)`
- Layer 2 — Service Control Policy `(org plane)`
- Layer 3 — Account-level enforced guardrail configuration `(workload plane)`
- Layer 4 — Per-app guardrail attachment `(workload plane)`
- How the layers compose
- What's in this repo
- CDK stacks
- Python scripts
- Attaching a guardrail — two options
- Option A — Per-application attachment (Layer 4)
- Option B — Account-level enforced configuration (Layer 3)
- Set — enforce on all models except embeddings
- Static artifacts (not deployed by CDK)
- Quickstart
- One-time install (creates .venv and installs python deps)
- Verify everything green before deploying
- Deploy single-region guardrail + dashboard
- Capture data
- Tear down when done
- Configuration
- What gets deployed
- Cost
- CI/CD with runtime test as release gate
- Dev tooling
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: One-time install (creates .venv and installs python deps)

> make install

### Architecture and design: Architecture

> The diagram shows only

### Limitations and security: Security

> See SECURITY.md for known

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 119,788 |
| TypeScript | 29,620 |
| Makefile | 2,681 |
| JavaScript | 152 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-18T06:28:05Z
- Last pushed: 2026-11-18T05:24:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide)
- [README](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide/issues)
- [Releases](https://github.com/aws-samples/sample-enforce-bedrock-guardrails-org-wide/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
