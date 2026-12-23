# cdklabs/github-merit-badger

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/github-merit-badger
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T08:59:55+00:00

## Project purpose

Welcome to the GitHub Merit Badger! This is a GitHub Action that can add well-known merit badges to pull requests that come in to your repository. It will gamify contributions and galvanize the open-source community to contribute more and more to your project!

## Why this project is used

Welcome to the GitHub Merit Badger! This is a GitHub Action that can add well-known merit badges to pull requests that come in to your repository. It will gamify contributions and galvanize the open-source community to contribute more and more to your project!

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, heap-js, jest, jest-junit, projen, projen-github-action-typescript, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/achievement-badger.ts, src/badger.ts, src/leaderboard-badger.ts

## Setup and usage

- Getting Started: This Action is meant to be run on pull requests only. The below example calls this
- Getting Started: GitHub Action with the following rules:
- Getting Started: - Contributors with no merged PRs in the repository are labeled first-time-contributor.
- Getting Started: - Contributors with 1 - 4 merged PRs are labeled repeat-contributor.
- Getting Started: - Contributors with 5+ merged PRs are labeled allstar-contributor.
- Getting Started: name: add-merit-badger
- Getting Started: runs-on: ubuntu-latest
- Getting Started: - uses: cdklabs/github-merit-badger@main

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/github-merit-badger/blob/main/README.md
- README SHA: ee09d874c7cd9ad2e2818151b29f8d4b343cb076
- Manifests: package.json
- Sampled source files: src/index.ts, src/achievement-badger.ts, src/badger.ts, src/leaderboard-badger.ts
- Git tree state: captured
- Evidence fingerprint: d228b74de3e80013f8d208c92b969d1a322dce81717c10f7ac63d9ee8e57e1d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
