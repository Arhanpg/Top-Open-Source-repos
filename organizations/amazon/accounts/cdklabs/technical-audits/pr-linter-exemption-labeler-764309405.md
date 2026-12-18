# cdklabs/pr-linter-exemption-labeler

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/pr-linter-exemption-labeler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:53:04+00:00

## Project purpose

Apply exemption labels on PRs so that reviewers can more easily see pull requests that need attention even if they do not have a passing build or are not passing the PR Linter validation

## Why this project is used

Apply exemption labels on PRs so that reviewers can more easily see pull requests that need attention even if they do not have a passing build or are not passing the PR Linter validation

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @octokit/graphql, @octokit/rest, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, constructs, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, jest, jest-junit, prettier, projen, projen-github-action-typescript, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/common-types.ts, src/condition-result.ts, src/conditions.ts

## Setup and usage

- Usage: Configure to run on comments on open PRs that are not authored by aws-cdk-automation:
- Usage: name: pr-linter-exemption-labeler
- Usage: if: ${{ (github.event.issue.pull_request) && (github.event.issue.state == 'open') }}
- Usage: runs-on: ubuntu-latest
- Usage: - uses: TheRealAmazonKendra/pr-linter-exemption-labeler@main
- Usage: github-token: ${{ secrets.PROJEN.GITHUB_TOKEN }}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/pr-linter-exemption-labeler/blob/main/README.md
- README SHA: 19d3f7bd8450f5861f07fada459e2e2ced06091d
- Manifests: package.json
- Sampled source files: src/index.ts, src/common-types.ts, src/condition-result.ts, src/conditions.ts
- Git tree state: captured
- Evidence fingerprint: de642b850647ad1e8f4cc20cceac56dcfd24a91826518152808f5cc4b2913869

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
