# aws-samples/sample-cloud-mode

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloud-mode](https://github.com/aws-samples/sample-cloud-mode)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloud-mode/blob/main/README.md)
- README blob SHA: 56505ed4ed218202dab28a523307ac96210985e5
- README bytes captured: 40617
- README truncated at capture limit: False
- Repository ID: 1397566892
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:46:25+00:00

### Short excerpt (up to 300 words)

> 1. You ask pi Onboarding is split into **Compute:** one deployed **AgentCore Cloud Mode is currently Cloud Mode is currently

### README headings

- Sample: hosting an open-source coding agent on Amazon Bedrock AgentCore
- What it does
- What gets deployed
- Things to know before you deploy
- Requirements & limitations (read first)
- Quick start (recommended)
- Components
- Architecture
- Design decisions (baked in)
- Manual setup
- 1. Deploy infrastructure
- → secrets cloud-mode/gh-*-isotest, runtime cloud_mode_worker_isotest
- Your data and service improvement
- 2. Configure the extension
- edit region / agentRuntimeArn (AgentRuntimeArn output) / githubOwner
- optional: set "deliveryMode" to "pull-request" (default) or "direct-merge"
- optional: "delegableRepos": ["owner/repo", "owner/*"] — which repositories this
- project may delegate to (default: the selected repo only)
- optional: "autoConfirm": true — skip the pre-launch confirmation (batch use)
- 3. Use it
- Delivery mode
- Validation gate (`CLOUD_MODE_VALIDATE_CMD`) — set this for `direct-merge`
- Project toolchains in the worker image
- worker/Dockerfile — extend the system-deps layer with your project's toolchain.
- Toolchains that aren't apt packages (installed to a PATH the runtime user sees):
- RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y      # Rust
- RUN curl -fsSL https://go.dev/dl/go1.22.linux-arm64.tar.gz | tar -C /usr/local -xz
- Isolation inside the session
- Building & verifying
- Static analysis (`npm run sast`)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> 1. You ask pi

### Getting started and usage: Quick start (recommended)

> Onboarding is split into

### Architecture and design: Architecture

> **Compute:** one deployed **AgentCore

### Technology and requirements: Requirements & limitations (read first)

> Cloud Mode is currently

### Limitations and security: Requirements & limitations (read first)

> Cloud Mode is currently

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 363,867 |
| TypeScript | 174,379 |
| Shell | 26,627 |
| Dockerfile | 8,948 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- cdk/package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, constructs, tsx, typescript
- worker/Dockerfile (capture: captured)
- worker/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-sts, @aws-sdk/credential-provider-node, @earendil-works/pi-coding-agent
- .pi/extensions/cloud-mode/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @types/node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-15T07:51:52Z
- Last pushed: 2026-11-03T10:21:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloud-mode)
- [README](https://github.com/aws-samples/sample-cloud-mode/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloud-mode/issues)
- [Releases](https://github.com/aws-samples/sample-cloud-mode/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
