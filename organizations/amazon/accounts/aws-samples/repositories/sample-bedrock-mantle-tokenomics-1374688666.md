# aws-samples/sample-bedrock-mantle-tokenomics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-mantle-tokenomics](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics/blob/main/README.md)
- README blob SHA: 491bfe28d42f115327c0ebdf9162168269524e10
- README bytes captured: 13806
- README truncated at capture limit: False
- Repository ID: 1374688666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:47:36+00:00

### Short excerpt (up to 300 words)

> IDE / portal chat python -m pip install Developers authenticate in-app with

### README headings

- Tokenomics
- Architecture
- How it works
- Cost model: per-developer mantle projects
- Components
- Project structure
- Deploy
- 1. Bootstrap CDK in the target account/region (once per account+region; skip if already done).
- 2. Backend dependencies + deploy the stack
- 3. Build each frontend, then redeploy so the assets ship. No .env.local needed:
- config is injected at deploy time (see "Region/account portability" below).
- Region/account portability
- Seed the demo data
- Passwords are read from env vars (never hardcoded) or an uncommitted scripts/.env.local
- (copy scripts/.env.local.example). Both are REQUIRED, must be >= 12 chars, and must differ
- (the admin credential is deliberately separate from the developer one). The seed refuses to
- run until both are set.
- Using it from an IDE (or the portal chat)
- Model API formats and gateway routes
- How Tokenomics handles this
- Authentication & security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> IDE / portal chat

### Technology and requirements: 2. Backend dependencies + deploy the stack

> python -m pip install

### Limitations and security: Authentication & security

> Developers authenticate in-app with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 203,546 |
| JavaScript | 149,970 |
| CSS | 28,565 |
| HTML | 1,331 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- frontend-admin/package.json (capture: captured) — dependency clues: @vitejs/plugin-react, amazon-cognito-identity-js, react, react-dom, recharts, vite
- frontend-portal/package.json (capture: captured) — dependency clues: @vitejs/plugin-react, amazon-cognito-identity-js, react, react-dom, recharts, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-29T19:56:34Z
- Last pushed: 2026-11-03T04:51:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics)
- [README](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-mantle-tokenomics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
