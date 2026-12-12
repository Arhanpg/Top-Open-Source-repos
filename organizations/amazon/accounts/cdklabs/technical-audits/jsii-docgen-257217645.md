# cdklabs/jsii-docgen

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/jsii-docgen
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:30:02+00:00

## Project purpose

Generates markdown reference documentation for jsii modules.

## Why this project is used

Generates reference documentation for jsii modules

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-s3, @aws-cdk/core, @jsii/spec, @stylistic/eslint-plugin, @types/fs-extra, @types/jest, @types/node, @types/prettier, @types/semver, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, case, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fast-glob, fs-extra, jest, jest-junit, jsii, jsii-pacmak, jsii-reflect, jsii-rosetta, json-stream-stringify, projen, semver, ts-jest, ts-node, typescript, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/cli.ts, src/docgen/render/json.ts, src/docgen/render/markdown-doc.ts

## Setup and usage

- Usage: You can use this as a command line tool or as a library if you need more control.
- Usage: Will produce a file called API.md with the api reference for this module.
- Usage: import { Documentation, Language } from 'jsii-docgen';
- Usage: const docs = await Documentation.forProject('.');
- Usage: const markdown = await docs.toMarkdown({ language: Language.TYPESCRIPT }).render(); // returns a markdown string
- Usage: const json = await docs.toJson({ language: Language.TYPESCRIPT }).render(); // returns a JSON object
- Usage: Curreently jsii-docgen supports generating documentation in the following languages:
- Usage: - TypeScript (typescript)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/jsii-docgen/blob/main/README.md
- README SHA: c1a7a8e77624acc4a2f63466d13386620e5ea276
- Manifests: package.json, test/__fixtures__/libraries/construct-library/package.json, test/__fixtures__/libraries/lib-with-doc-overrides/package.json, test/__fixtures__/libraries/lib-with-intersections/package.json
- Sampled source files: src/index.ts, src/cli.ts, src/docgen/render/json.ts, src/docgen/render/markdown-doc.ts
- Git tree state: captured
- Evidence fingerprint: 45f3238a2cbd8d6489496f74c418c8c4d1bfd86fdda384aafe7098a22a80c262

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
