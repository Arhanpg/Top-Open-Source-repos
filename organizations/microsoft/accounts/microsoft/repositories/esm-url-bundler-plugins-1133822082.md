# microsoft/esm-url-bundler-plugins

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/esm-url-bundler-plugins](https://github.com/microsoft/esm-url-bundler-plugins)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/esm-url-bundler-plugins/blob/main/README.md)
- README blob SHA: 8fa7278fa9f638b409ca9b0a987b67ff525084b8
- README bytes captured: 4879
- README truncated at capture limit: False
- Repository ID: 1133822082
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Bundler plugins that preserve new URL('./file.js?esm', import.meta.url) semantics after bundling

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:50:47+00:00

### Short excerpt (up to 300 words)

> Bundler plugins that preserve the semantics of new URL('./file.js', import.meta.url) after bundling. This library simplifies the distribution of libraries that use web workers, such as

### README headings

- esm-url-plugin
- The Problem
- Bundler Workarounds
- The Solution: `?esm` Query Parameter
- Specification
- Syntax
- Semantics
- Path Resolution
- Bundling
- URL Replacement
- Packages
- Parcel
- Installation
- For Webpack
- For Rollup
- For Vite (uses the Rollup plugin)
- For esbuild
- Usage
- Webpack
- Rollup
- Vite
- esbuild
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: esm-url-plugin

> Bundler plugins that preserve the semantics of new URL('./file.js', import.meta.url) after bundling. This library simplifies the distribution of libraries that use web workers, such as

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 86,169 |
| JavaScript | 3,123 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @parcel/config-default, @parcel/core, @playwright/test, @rollup/plugin-node-resolve, @rollup/plugin-typescript, @types/jest, @types/node, diff, esbuild, html-webpack-plugin, jest, prettier, rimraf, rollup, ts-jest, typescript, vite, webpack, zod
- packages/common/package.json (capture: captured) — dependency clues: rollup
- packages/esbuild/package.json (capture: captured) — dependency clues: @vscode/esm-url-plugin-common, esbuild, rollup
- packages/rollup/package.json (capture: captured) — dependency clues: @vscode/esm-url-plugin-common, rollup
- packages/webpack/package.json (capture: captured) — dependency clues: @vscode/esm-url-plugin-common, rollup, webpack

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 3
- Last updated: 2026-12-02T10:38:21Z
- Last pushed: 2026-12-04T19:15:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/esm-url-bundler-plugins)
- [README](https://github.com/microsoft/esm-url-bundler-plugins/blob/main/README.md)
- [Issues](https://github.com/microsoft/esm-url-bundler-plugins/issues)
- [Releases](https://github.com/microsoft/esm-url-bundler-plugins/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
