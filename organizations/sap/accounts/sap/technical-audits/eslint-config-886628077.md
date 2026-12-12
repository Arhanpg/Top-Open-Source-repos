# SAP/eslint-config

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/eslint-config
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:25:38+00:00

## Project purpose

Set of linting rules for JavaScript/TypeScript based projects in SAP ecosystem. Don't be special, just use this standard configuration.

## Why this project is used

Set of linting rules for JavaScript/TypeScript based project in SAP ecosystem.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @sap/eslint-config, @swc/jest, @tsconfig/node16, @types/fs-extra, @types/jest, del, eslint, eslint-config-prettier, eslint-plugin-prettier, execa, fs-extra, globals, husky, is-ci, jest, jest-junit, lint-staged, prettier, typescript, typescript-eslint
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: configs/index.js, configs/base.js, configs/react.js, configs/typescript.js

## Setup and usage

- Installation: 1. Run in the project root directory:
- Installation: npm install --save-dev eslint @sap/eslint-config
- Installation: 2. Create eslint.config.js in the project root:
- Installation: const { configs } = require("@sap/eslint-config");
- Installation: module.exports = configs.recommended;

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/eslint-config/blob/main/README.md
- README SHA: cf19e424b6edd9d81e14aa397dffe1d87b24fcc6
- Manifests: package.json, examples/monorepo/package.json, examples/standalone/package.json, examples/monorepo/packages/my-package-1/package.json, examples/monorepo/packages/my-package-2/package.json
- Sampled source files: configs/index.js, configs/base.js, configs/react.js, configs/typescript.js
- Git tree state: captured
- Evidence fingerprint: 61456e3e2a27bc8f29ae97c2f4aead526839aeb0e8e5c9fee79fdf2aee0a3faa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
