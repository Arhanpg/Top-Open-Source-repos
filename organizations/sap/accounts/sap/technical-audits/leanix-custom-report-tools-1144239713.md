# SAP/leanix-custom-report-tools

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/leanix-custom-report-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:14:54+00:00

## Project purpose

SAP LeanIX custom report tools: command line interface to initialize, develop and upload custom reports for SAP LeanIX Enterprise Architecture Management.

## Why this project is used

SAP LeanIX custom report tools

## Core features

- 🚀 Fast development with Vite's hot module replacement: 🚀 Fast development with Vite's hot module replacement
  - Evidence: README.md#Features
- 📦 Automatic bundling and optimization for SAP LeanIX reports: 📦 Automatic bundling and optimization for SAP LeanIX reports
  - Evidence: README.md#Features
- 🔧 Built-in TypeScript support: 🔧 Built-in TypeScript support
  - Evidence: README.md#Features
- 📤 One-command deployment to SAP LeanIX workspace: 📤 One-command deployment to SAP LeanIX workspace
  - Evidence: README.md#Features
- 🎯 Framework agnostic (works with vanilla JS, React, Vue, etc.) but provides react / react-ts template out of the box: 🎯 Framework agnostic (works with vanilla JS, React, Vue, etc.) but provides react / react-ts template out of the box
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @leanix/reporting, @sap/vite-plugin-leanix-custom-report, @types/fs-extra, @types/minimist, @types/node, @types/prompts, @types/react, @types/react-dom, @types/semver, @vitejs/plugin-react, app-root-path, chart.js, cli-table3, eslint, eslint-plugin-react-hooks, fs-extra, https-proxy-agent, httpxy, jwt-decode, kolorist, lefthook, minimist, oauth4webapi, open, openapi-fetch, openapi-typescript, prettier, prompts, react, react-dom, rimraf, semver, short-uuid, tar, transparent-proxy, tsup, typescript, typescript-eslint, undici, vite, vitest, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/core/src/index.ts, packages/create-custom-report/src/index.ts, packages/vite-plugin/src/index.ts, packages/core/src/auth.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: Always ensure to add lxr.json to your .gitignore. This file stores sensitive credentials (OAuth tokens, client secrets, and/or API tokens) and must never be committed to version control. It can exist at two levels — project-level (./lxr.json, takes precedence) and user-level (~/.leanix/lxr.json on macOS/Linux, %APPDATA%\leanix\lxr.json on Windows).
- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/leanix-custom-report-tools/blob/main/README.md
- README SHA: ff6d3e6399e98282337520af4311315ef69abdf6
- Manifests: package.json, packages/core/package.json, packages/create-custom-report/package.json, packages/vite-plugin/package.json, packages/create-custom-report/templates/react-ts/package.json
- Sampled source files: packages/core/src/index.ts, packages/create-custom-report/src/index.ts, packages/vite-plugin/src/index.ts, packages/core/src/auth.ts
- Git tree state: captured
- Evidence fingerprint: 98d491e799a35b66674287928f0921ad02f9202d8830bcd5d4f7c42c6ae55a99

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
