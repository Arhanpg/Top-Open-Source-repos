# awslabs/amazon-quicksight-embedding-sdk

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-quicksight-embedding-sdk
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:41:13+00:00

## Project purpose

&nbsp; Thank you for using the Amazon QuickSight JavaScript SDK. You can use this SDK to embed Amazon QuickSight in your HTML.

## Why this project is used

A SDK to help users embed QuickSight dashboards on other pages.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-quicksight, @babel/cli, @babel/core, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-typescript, @babel/runtime, @microsoft/api-extractor, @rollup/plugin-alias, @rollup/plugin-babel, @rollup/plugin-eslint, @rollup/plugin-node-resolve, @rollup/plugin-terser, @rollup/plugin-typescript, @testing-library/jest-dom, @types/jest, @types/node, @types/punycode, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, acorn, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-environment-jsdom, jsdom, prettier, punycode, rollup, rollup-plugin-analyzer, rollup-plugin-delete, rollup-plugin-serve, rollup-plugin-sourcemaps, ts-jest, tsc-alias, tslib, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common/embedding-context/index.ts, src/common/event-manager/index.ts, src/common/events/index.ts, src/common/events/messages/change/index.ts

## Setup and usage

- Installation: **Option 1:** Use the Amazon QuickSight Embedding SDK in the browser:
- Installation: const onLoad = async () => {
- Installation: const embeddingContext = await QuickSightEmbedding.createEmbeddingContext();
- Installation: **Option 2:** Install the Amazon QuickSight Embedding SDK in NodeJs:
- Installation: npm install amazon-quicksight-embedding-sdk
- Installation: and then use it in your code using require syntax
- Installation: const QuickSightEmbedding = require("amazon-quicksight-embedding-sdk");
- Installation: const embeddingContext = await QuickSightEmbedding.createEmbeddingContext();

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-quicksight-embedding-sdk/blob/master/README.md
- README SHA: 4ea9fcacede4d6af7edb7e2e9e5cbac45dde58aa
- Manifests: package.json
- Sampled source files: src/common/embedding-context/index.ts, src/common/event-manager/index.ts, src/common/events/index.ts, src/common/events/messages/change/index.ts
- Git tree state: captured
- Evidence fingerprint: 1773ac29739729cce015d7adfba8464b8fbc593ce9113f237c1ce7338bce0410

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
