# aws-samples/sample-eks-agent-pr-preview-url

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-agent-pr-preview-url](https://github.com/aws-samples/sample-eks-agent-pr-preview-url)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-agent-pr-preview-url/blob/main/README.md)
- README blob SHA: bd204285ee920242dc74d348a8f9b0d742fdfb29
- README bytes captured: 12868
- README truncated at capture limit: False
- Repository ID: 1331347300
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:52:25+00:00

### Short excerpt (up to 300 words)

> **Auto preview per PR** Two layers: try the Read docs/ARCHITECTURE.md for the **To try it locally Preview access is **public

### README headings

- PR Preview Environments on Amazon EKS — agent-first
- Why this exists
- Prerequisites
- Quick start
- 1. Configure (three values)
- Edit the three values in project.env directly (it's the file every script sources):
- PROJECT_NAME (default pr-preview), GITHUB_ORG, AWS_REGION
- 2. Try it locally on kind (no AWS, no database)
- 3. Deploy to AWS EKS
- ⚠️ REQUIRED on the eksctl path — grant the deploy role Kubernetes RBAC. Without
- this the workflow authenticates to AWS fine, then every helm/kubectl call fails
- `Unauthorized`. (CDK does this automatically only on the pure-CDK cluster path.)
- 4. Drive the agent loop
- after you push a fix to a PR branch, record the SHA and:
- exits 0 when the preview is READY for that SHA; exits 1 with a structured
- failure.reason + remediation on failure — the loop an agent (or you) iterates on.
- What's here
- Features
- Configuration
- Testing & CI
- Architecture
- Security & contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Auto preview per PR**

### Getting started and usage: Quick start

> Two layers: try the

### Architecture and design: Architecture

> Read docs/ARCHITECTURE.md for the

### Technology and requirements: Prerequisites

> **To try it locally

### Limitations and security: Security & contributing

> Preview access is **public

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 168,154 |
| TypeScript | 67,667 |
| JavaScript | 38,354 |
| Dockerfile | 2,468 |
| Go Template | 2,243 |
| Makefile | 1,433 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- app/Dockerfile (capture: captured)
- app/package.json (capture: captured) — dependency clues: @types/node, @types/pg, @types/react, @types/react-dom, next, pg, react, react-dom, typescript, vitest
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript, vitest
- charts/preview-env/Chart.yaml (capture: captured)
- skills/preview-iterate/package.json (capture: captured) — dependency clues: vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-09-09T14:22:16Z
- Last pushed: 2026-11-21T08:10:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-agent-pr-preview-url)
- [README](https://github.com/aws-samples/sample-eks-agent-pr-preview-url/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-agent-pr-preview-url/issues)
- [Releases](https://github.com/aws-samples/sample-eks-agent-pr-preview-url/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
