# NVIDIA/Personal-AI-Router

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Personal-AI-Router
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T09:00:11+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Router that virtually distributes inference across connected devices in the home.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, TypeScript, CSS, JavaScript, Python, Shell, NSIS, Swift, PowerShell, Batchfile, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @electron-toolkit/eslint-config-prettier, @electron-toolkit/eslint-config-ts, @electron-toolkit/tsconfig, @electron-toolkit/utils, @fiahfy/icns, @nvidia/foundations-react-core, @tailwindcss/postcss, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, @vitest/coverage-v8, axios, eapnoob, electron, electron-builder, electron-log, electron-updater, electron-vite, eslint, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-react-refresh, github.com/Microsoft/go-winio, github.com/cenkalti/backoff, github.com/grandcat/zeroconf, github.com/miekg/dns, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/tools, jsdom, knip, license-checker-rseidelsohn, lucide-react, nvpair-shared, overlayscrollbars, overlayscrollbars-react, postcss, prettier, react, react-dom, react-flip-toolkit, tailwindcss, tsx, typescript, vite, vitest, zustand
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: desktop/src/electron/connector/index.ts, desktop/src/electron/index.ts, desktop/src/electron/ipc/index.ts, desktop/src/electron/updater/index.ts

## Setup and usage

- Quick start: Download a released build and use the desktop application. That is the path we
- Quick start: recommend and the one the rest of this guide assumes. Building from source and
- Quick start: the terminal interface both exist for good reasons — changing PAIR, and machines
- Quick start: with no desktop — but neither is the ordinary way in. Those are covered in
- Quick start: Building and running PAIR from source and

## Limitations and caveats

- Platform support: - [ ] Full support for Windows ARM64 systems.
- Platform support: - [ ] DGX Station support.
- Security: PAIR includes local HTTP endpoints, LAN discovery, a PIN-based trust bootstrap,
- Security: and cluster networking. Read SECURITY.md before deploying it on
- Security: an untrusted or shared network. Do not report vulnerabilities in a public issue.

## Evidence and provenance

- README: https://github.com/NVIDIA/Personal-AI-Router/blob/develop/README.md
- README SHA: 95f313b6bc49c56d867404691af60f284237be1f
- Manifests: Makefile, desktop/package.json, scripts/collectlogs/go.mod, scripts/inference-dispatcher/go.mod, services/eap-noob/go.mod, services/nvpair-cluster-manager/go.mod
- Sampled source files: desktop/src/electron/connector/index.ts, desktop/src/electron/index.ts, desktop/src/electron/ipc/index.ts, desktop/src/electron/updater/index.ts
- Git tree state: captured
- Evidence fingerprint: f61f4ce5ac5e53d702218a87b844df21fa7952b7046292a8b4fc708325aef153

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
