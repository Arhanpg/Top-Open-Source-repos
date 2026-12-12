# cdklabs/close-stale-prs

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/close-stale-prs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:58:03+00:00

## Project purpose

Common "stale issue/PR" GitHub Actions will trigger on any activity from either side.

## Why this project is used

Common "stale issue/PR" GitHub Actions will trigger on any activity from either side.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @octokit/graphql, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vercel/ncc, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, projen, projen-github-action-typescript, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/stale-prs.ts, .projenrc.ts

## Setup and usage

- Usage: Configure an action that runs once per day:
- Usage: # Cron format: min hr day month dow
- Usage: rix0rrr/close-stale-prs:
- Usage: runs-on: ubuntu-latest
- Usage: - uses: rix0rrr/close-stale-prs@main
- Usage: github-token: ${{ secrets.GITHUB_TOKEN }}
- Usage: important-checks-regex: build1|build2
- Usage: skip-labels: label1,label2

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/close-stale-prs/blob/main/README.md
- README SHA: 848e3e7396241a944b10b3198cdaff690648233a
- Manifests: package.json
- Sampled source files: src/index.ts, src/stale-prs.ts, .projenrc.ts
- Git tree state: captured
- Evidence fingerprint: dd3a309de57e09d28f137ea9c59bae55857638bf340509c08925232469fead7a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
