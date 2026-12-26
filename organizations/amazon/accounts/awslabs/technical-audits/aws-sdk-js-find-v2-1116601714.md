# awslabs/aws-sdk-js-find-v2

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-sdk-js-find-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:14:28+00:00

## Project purpose

CLI to find resources which call AWS using JavaScript SDK v2

## Why this project is used

CLI to find resources which call AWS using JavaScript SDK v2

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-lambda, @aws-sdk/client-sts, @changesets/cli, @rollup/plugin-commonjs, @rollup/plugin-json, @rollup/plugin-node-resolve, @rollup/plugin-terser, @rspack/cli, @rspack/core, @tsconfig/node-ts, @tsconfig/node20, @types/node, aws-sdk, cli-table3, commander, compare-versions, esbuild, husky, lint-staged, node-stream-zip, oxc-parser, oxfmt, oxlint, p-limit, rolldown, rollup, typescript, vitest, webpack, webpack-cli
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/utils/__fixtures__/v2/index.js, src/utils/__fixtures__/v3/index.js, src/cli.spec.ts, src/cli.ts

## Setup and usage

- Usage: Running npx @aws-sdk/find-v2 returns help information.
- Usage: $ npx @aws-sdk/find-v2
- Usage: Usage: @aws-sdk/find-v2 [options] [command]
- Usage: CLI to find resources which call AWS using JavaScript SDK v2
- Usage: -v, --version output the version number
- Usage: -h, --help display help for command
- Usage: lambda Scans Lambda Node.js Functions for JavaScript SDK v2.
- Usage: help [command] display help for command

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-sdk-js-find-v2/blob/main/README.md
- README SHA: 1820d809c5b023262ac3b4810a7c9d0649c72485
- Manifests: package.json, scripts/Dockerfile
- Sampled source files: src/utils/__fixtures__/v2/index.js, src/utils/__fixtures__/v3/index.js, src/cli.spec.ts, src/cli.ts
- Git tree state: captured
- Evidence fingerprint: da41e6bf77935443a0a6b0f87fa6d21e13371666bcd1e960a82b4a45678ef562

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
