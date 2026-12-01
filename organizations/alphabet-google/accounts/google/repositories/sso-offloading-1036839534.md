# google/sso-offloading

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/sso-offloading](https://github.com/google/sso-offloading)
- Default branch: main
- README: [Open upstream README](https://github.com/google/sso-offloading/blob/main/README.md)
- README blob SHA: 89e2b17251ac155645dfa762e0345716081b5a87
- README bytes captured: 6318
- README truncated at capture limit: False
- Repository ID: 1036839534
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Offloading Single Sign-On (SSO) authentication flows from Isolated Web Apps and Chrome Apps to a dedicated Chrome Extension helper.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T15:47:01+00:00

### Short excerpt (up to 300 words)

> Copyright 2025 Google LLC import { createSsoOffloadingConnector, SsoOffloadingConnectorError 1. **Listens for Requests:**

### README headings

- sso-offloading
- SSO Offloading Extension
- How It Works ⚙️
- SSO Offloading Connector
- How It Works ⚙️
- Example Usage
- Dev setup
- Build the core SSO Connector and offloading extension
- Build the Chrome App example
- Build the Isolated Web App (IWA) example (optional, .swbn can be downloaded from this repo, bundle id: yr57inu2f27fji2d2xd2lj7fjt3scdhby3bs7s4vdxh3rrujkdnaaaic, version 1.0.0)
- Note: This may require a pre-generated key.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Copyright 2025 Google LLC

### Getting started and usage: Example Usage

> import { createSsoOffloadingConnector, SsoOffloadingConnectorError

### Architecture and design: How It Works ⚙️

> 1. **Listens for Requests:**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 36,370 |
| JavaScript | 7,408 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, @types/chrome, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, eslint, eslint-config-prettier, eslint-plugin-prettier, globals, prettier, typescript-eslint, vitest
- examples/chrome-app-example/package.json (capture: captured) — dependency clues: sso-offloading-connector, vite, vite-plugin-static-copy
- examples/simple-iwa-example/package.json (capture: captured) — dependency clues: @types/node, dotenv, rollup, rollup-plugin-webbundle, sso-offloading-connector, typescript, vite, vite-plugin-html-inject, wbn-sign
- packages/extension/package.json (capture: captured) — dependency clues: @types/chrome, typescript, vite, vite-plugin-static-copy
- packages/sso-offloading-connector/package.json (capture: captured) — dependency clues: @types/chrome, tsup, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-07-21T09:43:38Z
- Last pushed: 2026-04-06T21:36:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/sso-offloading)
- [README](https://github.com/google/sso-offloading/blob/main/README.md)
- [Issues](https://github.com/google/sso-offloading/issues)
- [Releases](https://github.com/google/sso-offloading/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
