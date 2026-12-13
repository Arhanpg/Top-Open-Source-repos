# cdklabs/jsii-srcmak

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/jsii-srcmak
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:48:30+00:00

## Project purpose

> Generates [jsii] source files for multiple languages from TypeScript.

## Why this project is used

Generate multi-language object-oriented source code from typescript

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/fs-extra, @types/jest, @types/ncp, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fs-extra, jest, jest-junit, jsii, jsii-pacmak, jsii-rosetta, ncp, projen, ts-jest, ts-node, typescript, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, example/lib/main.d.ts, example/lib/main.js, example/lib/main.ts

## Setup and usage

- Usage: This package can be either used as a library or through a CLI.
- Usage: The library entry point is the srcmak function:
- Usage: import { srcmak } from 'jsii-srcmak';
- Usage: await srcmak(srcdir[, options]);
- Usage: The CLI is jsii-srcmak:
- Usage: $ jsii-srcmak srcdir [OPTIONS]
- Usage: The srcdir argument points to a directory tree that includes TypeScript files
- Usage: which will be translated through jsii to one of the supported languages.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/jsii-srcmak/blob/main/README.md
- README SHA: 588fa4d7791030d00e42a3d217c6cc10a002d966
- Manifests: package.json
- Sampled source files: src/index.ts, example/lib/main.d.ts, example/lib/main.js, example/lib/main.ts
- Git tree state: captured
- Evidence fingerprint: 76699f727fc0c8810f5e7b17e3ed49c4ef20289096b49091295b455c0c0ca845

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
