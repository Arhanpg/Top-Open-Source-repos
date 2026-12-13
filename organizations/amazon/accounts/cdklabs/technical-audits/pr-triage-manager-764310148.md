# cdklabs/pr-triage-manager

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/pr-triage-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:04:18+00:00

## Project purpose

This action helps triage PRs that come into a repository by porting them over from linked issues.

## Why this project is used

This action helps triage PRs that come into a repository by porting them over from linked issues.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.js, src/index.ts, lib/copy-issue-labels.d.ts, lib/copy-issue-labels.js

## Setup and usage

- Usage: You can use this action in a workflow like this:
- Usage: runs-on: ubuntu-latest
- Usage: - uses: kaizen3031593/pr-triage-manager@main
- Usage: github-token: "${{ secrets.GITHUB_TOKEN }}"
- Usage: This assumes that your repository has the following labeling conventions:
- Usage: - priority: p0, p1, p2
- Usage: - classification: bug, feature-request
- Usage: - effort: effort-small, effort-medium, effort-large

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/pr-triage-manager/blob/main/README.md
- README SHA: 12d7899331087c2fbd3065c59a8e5248ae2a1e79
- Manifests: package.json
- Sampled source files: lib/index.js, src/index.ts, lib/copy-issue-labels.d.ts, lib/copy-issue-labels.js
- Git tree state: captured
- Evidence fingerprint: c71d2607d4d8545194f55d0c9054fdde0e796377ea2aeb3344d144298d1eed09

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
