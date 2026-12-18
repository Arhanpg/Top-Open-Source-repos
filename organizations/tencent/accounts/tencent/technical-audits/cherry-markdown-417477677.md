# Tencent/cherry-markdown

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/cherry-markdown
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:46:57+00:00

## Project purpose

English | 简体中文

## Why this project is used

✨ A Markdown Editor

## Core features

- **Out-of-the-box** — Instantiate with a single call; most common Markdown syntax (headings, TOC, flowcharts, formulas, etc.) works by default.: **Out-of-the-box** — Instantiate with a single call; most common Markdown syntax (headings, TOC, flowcharts, formulas, etc.) works by default.
  - Evidence: README.md#Features
- **Easy to extend** — Pure JavaScript implementation, no framework dependency (Angular/Vue/React only serve as container environments). Custom syntax, toolbar bu: **Easy to extend** — Pure JavaScript implementation, no framework dependency (Angular/Vue/React only serve as container environments). Custom syntax, toolbar buttons and themes are all supported.
  - Evidence: README.md#Features
- **Streaming rendering** — Purpose-built for AI Chat scenarios. Auto-completes unfinished Markdown fragments during token streaming to prevent raw source flashin: **Streaming rendering** — Purpose-built for AI Chat scenarios. Auto-completes unfinished Markdown fragments during token streaming to prevent raw source flashing.
  - Evidence: README.md#Features
- **Rich editing experience** — Multi-cursor editing, floating & bubble toolbars, floating TOC, input autocomplete, VIM mode, shortcut key customization, and them: **Rich editing experience** — Multi-cursor editing, floating & bubble toolbars, floating TOC, input autocomplete, VIM mode, shortcut key customization, and theme switching.
  - Evidence: README.md#Features
- **Powerful diagrams & media** — Mermaid diagrams (with drag-to-resize and alignment), math formulas, table-to-chart, image resize & alignment, audio/video embed: **Powerful diagrams & media** — Mermaid diagrams (with drag-to-resize and alignment), math formulas, table-to-chart, image resize & alignment, audio/video embedding.
  - Evidence: README.md#Features
- **Export & interoperability** — Paste from rich text as Markdown, export to Image / PDF, WYSIWYG editing for images and tables.: **Export & interoperability** — Paste from rich text as Markdown, export to Image / PDF, WYSIWYG editing for images and tables.
  - Evidence: README.md#Features
- **High performance & secure** — Partial rendering & partial update; built-in whitelist filtering and DomPurify to prevent XSS.: **High performance & secure** — Partial rendering & partial update; built-in whitelist filtering and DomPurify to prevent XSS.
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, SCSS, CSS, Rust, Dockerfile, NSIS, HTML, Handlebars
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/eslint-parser, @babel/preset-env, @changesets/cli, @cherry-markdown/changesets-changelog-github, @cherry-markdown/miniprogram, @commitlint/config-conventional, @eslint/eslintrc, @eslint/js, @fastify/static, @nestjs/axios, @nestjs/cli, @nestjs/common, @nestjs/config, @nestjs/core, @nestjs/mapped-types, @nestjs/platform-fastify, @nestjs/schematics, @nestjs/swagger, @nestjs/testing, @swc/cli, @swc/core, @types/jest, @types/js-yaml, @types/mocha, @types/node, @types/react, @types/react-dom, @types/supertest, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, @vitest/coverage-v8, @vue/typescript-plugin, axios, cherry-markdown, class-transformer, class-validator, commitlint, esbuild, eslint, eslint-config-prettier, eslint-config-tencent, eslint-plugin-prettier, eslint-plugin-react-hooks, eslint-plugin-react-refresh, fastify, globals, husky, jest, js-yaml, juice, prettier, react, react-dom, reflect-metadata, remove, rxjs, source-map-support, supertest, ts-jest, ts-loader, ts-node, tsconfig-paths, typescript, typescript-eslint, vite, vite-plus, vitest, vue-eslint-parser, vue-tsc
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/cherry-markdown/src/index.js, packages/cherry-markdown/src/locales/index.js, packages/cherry-markdown/src/utils/toolkit/index.js, packages/client/src-tauri/src/implement/mod.rs

## Setup and usage

- CDN usage: Use the UMD artifact for a regular tag, and pin the package version:
- CDN usage: The UMD artifact exposes the global Cherry variable. For native ESM:
- CDN usage: import Cherry from 'https://cdn.jsdelivr.net/npm/cherry-markdown@0.11.9/dist/cherry-markdown.esm.js';
- CDN usage: const cherry = new Cherry({ id: 'markdown-container' });
- CDN usage: Cherry provides multiple build artifacts (Full / Core / Stream / Engine) to fit different scenarios such as browser, Node.js, and AI Chat streaming. For usage examples, bundle differences, mermaid integration and dynamic import, please refer to **Build Artifacts Guide**.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/cherry-markdown/blob/dev/README.md
- README SHA: ef75ed271d1e1d04eace138b1c8bc6b25674c4fd
- Manifests: package.json, .cnb/Dockerfile, .devcontainer/Dockerfile, examples/cherry-markdown-publish/package.json, examples/miniProgram/package.json, examples/react_demo/package.json
- Sampled source files: packages/cherry-markdown/src/index.js, packages/cherry-markdown/src/locales/index.js, packages/cherry-markdown/src/utils/toolkit/index.js, packages/client/src-tauri/src/implement/mod.rs
- Git tree state: captured
- Evidence fingerprint: f23d6b5bbe9aa076de1629d17d9d775c6a442b29faf021e9d7f0efdc1f1a03fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
