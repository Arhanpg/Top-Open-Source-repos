# aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2/blob/main/README.md)
- README blob SHA: f6b9f353c40ae410a70a74abf1e0189c8e6439d3
- README bytes captured: 12257
- README truncated at capture limit: False
- Repository ID: 1238621997
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A reference pattern for deploying full-stack AWS Amplify Gen 2 applications from Azure DevOps

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:26:38+00:00

### Short excerpt (up to 300 words)

> yarn install Node.js ≥ 20 Yarn

### README headings

- Azure DevOps Pipeline for AWS Amplify Gen 2
- Architecture
- Pipeline flow
- Monorepo structure
- Frontend deployment strategies
- Getting started
- Prerequisites
- Install and run locally
- Install all workspace dependencies
- Start the Amplify sandbox backend
- In another terminal — start both frontends
- Available scripts (from repo root)
- Pipeline setup
- 1. Azure DevOps configuration
- 2. AWS account setup (one-time, admin credentials)
- CDK bootstrap
- Attach policies to the pipeline role
- 3. Branch → environment mapping
- 4. Pipeline parameters
- Cleanup
- Preview (dry-run)
- Delete
- Documentation index
- Adopting this pattern
- Production hardening
- AWS WAF
- Create a WebACL and associate it with the distribution
- Access logging
- On the Distribution
- On the OriginBucket

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install all workspace dependencies

> yarn install

### Technology and requirements: Prerequisites

> Node.js ≥ 20 Yarn

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 20,721 |
| Shell | 14,328 |
| JavaScript | 4,542 |
| CSS | 3,038 |
| HTML | 301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @repo/eslint-config, @repo/typescript-config, esbuild, eslint, prettier, tsx, turbo, typescript
- apps/next-app/package.json (capture: captured) — dependency clues: @aws-amplify/adapter-nextjs, @next/eslint-plugin-next, @repo/backend, @repo/eslint-config, @repo/typescript-config, @repo/ui, @types/node, @types/react, @types/react-dom, aws-amplify, eslint, next, react, react-dom, sst, typescript
- apps/react-app/package.json (capture: captured) — dependency clues: @repo/eslint-config, @repo/typescript-config, @repo/ui, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, react, react-dom, typescript, vite
- packages/backend/package.json (capture: captured) — dependency clues: @aws-amplify/backend, @aws-amplify/backend-cli, @repo/eslint-config, @repo/typescript-config, aws-amplify, aws-cdk-lib, constructs, esbuild, tsx, typescript
- packages/config-eslint/package.json (capture: captured) — dependency clues: @eslint/js, @next/eslint-plugin-next, eslint, eslint-config-prettier, eslint-plugin-only-warn, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-turbo, globals, typescript, typescript-eslint
- packages/config-typescript/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-15T09:49:35Z
- Last pushed: 2026-07-28T01:00:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2)
- [README](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2/issues)
- [Releases](https://github.com/aws-samples/sample-ADO-Pipeline-for-Amplify-Gen-2/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
