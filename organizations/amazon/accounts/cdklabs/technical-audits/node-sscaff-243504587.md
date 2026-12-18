# cdklabs/node-sscaff

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/node-sscaff
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:50:36+00:00

## Project purpose

Stupid scaffolding: copies an entire directory with variable substitution and pre/post node.js hooks.

## Why this project is used

Stupid scaffolding: copies an entire directory with variable substitution

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, projen, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, lib/__tests__/fixture2/.hooks.sscaff.js, lib/__tests__/fixture3/.hooks.sscaff.js, lib/__tests__/fixture4/.hooks.sscaff.js

## Setup and usage

- Usage: Create a template directory with files and subdirectories. For example:
- Usage: Hello, my name is {{name}}!
- Usage: Now, use sscaff to create a copy and substitute:
- Usage: import { sscaff } from 'sscaff';
- Usage: await sscaff('my-first-template', 'outdir', {
- Usage: This will create the following:
- Usage: Hello, my name is oliver!

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/node-sscaff/blob/main/README.md
- README SHA: 399a9459817f9f2310fd2d50c9bce12eff85a06d
- Manifests: package.json
- Sampled source files: lib/index.ts, lib/__tests__/fixture2/.hooks.sscaff.js, lib/__tests__/fixture3/.hooks.sscaff.js, lib/__tests__/fixture4/.hooks.sscaff.js
- Git tree state: captured
- Evidence fingerprint: 1756f307625a376fa3eb99490cbd7cb2d9b922981a1e71e61a22a5ab54f817fd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
