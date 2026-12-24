# aws/aws-sdk-js-codemod

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-js-codemod
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:05:15+00:00

## Project purpose

This repository contains a collection of codemod scripts for use with [JSCodeshift][jscodeshift] that help update [AWS SDK for JavaScript][aws-sdk-js] APIs.

## Why this project is used

Codemod scripts to update AWS SDK for JavaScript APIs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @changesets/cli, @tsconfig/node18, @types/jscodeshift, @types/node, aws-sdk, jscodeshift, oxfmt, oxlint, tsx, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/transforms/index.ts, src/transforms/v2-to-v3/apis/index.ts, src/transforms/v2-to-v3/aws-util/index.ts, src/transforms/v2-to-v3/client-instances/index.ts

## Setup and usage

- Usage: - Optionally execute dry-run for the transform, and print transformed files on stdout:
- Usage: npx aws-sdk-js-codemod@latest --dry --print -t v2-to-v3 PATH...
- Usage: - Run transform, and make changes to files:
- Usage: npx aws-sdk-js-codemod@latest -t v2-to-v3 PATH...

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-js-codemod/blob/main/README.md
- README SHA: b87e90b7bf464cd87c2dd8373a82b1e4dcbc42c1
- Manifests: package.json
- Sampled source files: src/transforms/index.ts, src/transforms/v2-to-v3/apis/index.ts, src/transforms/v2-to-v3/aws-util/index.ts, src/transforms/v2-to-v3/client-instances/index.ts
- Git tree state: captured
- Evidence fingerprint: 150876365b2ebb58c550192a5a0ebb87dba55307fe754a888860ef58be0c301e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
