# aws-samples/sample-reusable-assets-toolkit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-reusable-assets-toolkit](https://github.com/aws-samples/sample-reusable-assets-toolkit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-reusable-assets-toolkit/blob/main/README.md)
- README blob SHA: 31e4bfc5220ff499e3d072e66347a8cae427997a
- README bytes captured: 12647
- README truncated at capture limit: False
- Repository ID: 1239456466
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:22:01+00:00

### Short excerpt (up to 300 words)

> pnpm install pnpm install

### README headings

- Reusable Asset Toolkit
- Problems We Solve
- How It Helps
- Workspace Layout
- `rat` crates
- `rat-cli` commands
- `infra` stacks
- Architecture
- Ingestion Pipeline
- tree-sitter based code chunking
- Supported repository types
- Search & MCP Surface
- Access Control
- Running
- binary: target/release/rat
- Infrastructure deployment
- 1. Install dependencies
- 2. Bootstrap CDK (one-time per AWS account/region)
- 3. Deploy all stacks
- Initial setup
- 1. Configure server endpoints and profile
- 2. Log in via Cognito (browser-based OIDC PKCE)
- 3. Initialize the database schema (required once after first CDK deployment)
- Indexing and searching
- Ingest a Git repo (detects the repo root automatically)
- First run performs a full index; subsequent runs are incremental,
- comparing Git tree hashes and only updating changed files
- Force full re-index regardless of state
- List indexed repos
- Check SQS queue status

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> pnpm install

### Technology and requirements: 1. Install dependencies

> pnpm install

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 184,419 |
| TypeScript | 107,454 |
| Python | 4,292 |
| JavaScript | 2,087 |
| CSS | 1,052 |
| HTML | 646 |
| Dockerfile | 377 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-cognito-identity, @aws-sdk/client-lambda, @aws-sdk/credential-providers, @aws/nx-plugin, @drskur/dcr-proxy, @drskur/oidc-provider-solid, @eslint/js, @kobalte/core, @nx-extend/terraform, @nx/eslint, @nx/eslint-plugin, @nx/js, @nx/vitest, @nx/workspace, @nxlv/python, @solidjs/router, @swc-node/register, @swc/core
- pyproject.toml (capture: captured) — dependency clues: idp_code.agent
- packages/agent/Dockerfile (capture: captured)
- packages/agent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, strands-agents
- packages/frontend/package.json (capture: captured) — dependency clues: @tailwindcss/vite, solid-devtools, solid-js, tailwindcss, typescript, vite, vite-plugin-solid
- packages/rat/Cargo.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-07-24T06:50:14Z
- Last pushed: 2026-08-07T09:49:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-reusable-assets-toolkit)
- [README](https://github.com/aws-samples/sample-reusable-assets-toolkit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-reusable-assets-toolkit/issues)
- [Releases](https://github.com/aws-samples/sample-reusable-assets-toolkit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
