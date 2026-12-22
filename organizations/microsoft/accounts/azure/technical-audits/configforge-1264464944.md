# Azure/ConfigForge

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ConfigForge
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:47:12+00:00

## Project purpose

**Create, compare, and share OSConfig security baselines—before changing a device.** Start with a Microsoft baseline or your own settings, review them visually, and export a baseline or review report. No CLI, administrator access, or Azure subscription is needed for authoring.

## Why this project is used

Open-source Electron tool for authoring, comparing, auditing, and applying OSConfig security baselines on test devices.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, PowerShell, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @configforge/core, @cyclonedx/cyclonedx-npm, @fluentui/react-components, @fluentui/react-icons, @monaco-editor/react, @playwright/test, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/js-yaml, @types/node, @types/pdfkit, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, concurrently, cross-env, dompurify, electron, electron-builder, electron-log, electron-updater, esbuild, eslint, eslint-config-prettier, fast-xml-parser, i18next, i18next-browser-languagedetector, js-yaml, jsdom, monaco-editor, pdfkit, png-to-ico, postcss, prettier, react, react-dom, react-i18next, react-router-dom, sharp, tailwindcss, typescript, vite, vitest, wait-on, zustand
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/desktop/src/locales/index.ts, packages/core/src/audit-pack/index.ts, packages/core/src/handlers/index.ts, packages/core/src/history/index.ts

## Setup and usage

- Quick start: run from source: Source builds are optional. Follow Build from source
- Quick start: run from source: for the separate Full and macOS Author commands and the supported Node
- Quick start: run from source: toolchain. You do not need Node.js to run a downloaded desktop build.

## Limitations and caveats

- Security: To report a security vulnerability, follow SECURITY.md.
- Security: **Do not** file security issues as public GitHub issues. ConfigForge does not
- Security: collect telemetry; see PRIVACY.md.

## Evidence and provenance

- README: https://github.com/Azure/ConfigForge/blob/main/README.md
- README SHA: 6b7f13dbc11b1e70637b31f9f764810b42804105
- Manifests: package.json, apps/desktop/package.json, packages/core/package.json
- Sampled source files: apps/desktop/src/locales/index.ts, packages/core/src/audit-pack/index.ts, packages/core/src/handlers/index.ts, packages/core/src/history/index.ts
- Git tree state: captured
- Evidence fingerprint: 4f4b44be04a8f79d2b91fff246668f1839391f165993624759cd8e155aec000c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
