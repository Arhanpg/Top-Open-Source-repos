# microsoft/Azure-Ledger-Explorer

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Azure-Ledger-Explorer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:11:16+00:00

## Project purpose

A TypeScript/React application for exploring and analyzing CCF (Confidential Consortium Framework) ledger data with querying capabilities.

## Why this project is used

CCF Ledger Explorer: Upload and analyze ledger files with ease.

## Core features

- **Ledger File Parsing**: Import and parse CCF ledger files with full transaction details: **Ledger File Parsing**: Import and parse CCF ledger files with full transaction details
  - Evidence: README.md#Features
- **Transaction Visualization**: Browse transactions with detailed information and search capabilities: **Transaction Visualization**: Browse transactions with detailed information and search capabilities
  - Evidence: README.md#Features
- **Governance Timeline**: Dedicated /governance view that groups member, node, service, proposal, and constitution events by sequence number with filter chips an: **Governance Timeline**: Dedicated /governance view that groups member, node, service, proposal, and constitution events by sequence number with filter chips and drill-down
  - Evidence: README.md#Features
- **Azure Integration**: Direct import from Azure File Shares using SAS tokens: **Azure Integration**: Direct import from Azure File Shares using SAS tokens
  - Evidence: README.md#Features
- **Persistent Storage**: Client-side SQLite database with OPFS VFS: **Persistent Storage**: Client-side SQLite database with OPFS VFS
  - Evidence: README.md#Features
- **Progressive Web App**: Install to your device, work offline, and get automatic updates: **Progressive Web App**: Install to your device, work offline, and get automatic updates
  - Evidence: README.md#Features
- **Clean UI**: Built with FluentUI React components and responsive design: **Clean UI**: Built with FluentUI React components and responsive design
  - Evidence: README.md#Features
- **State Management**: Efficient data handling with TanStack Query and optimistic updates: **State Management**: Efficient data handling with TanStack Query and optimistic updates
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, PowerShell, HTML, Bicep
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure-rest/confidential-ledger, @azure/storage-file-share, @eslint/js, @fluentui/react-components, @fluentui/react-icons, @microsoft/applicationinsights-react-js, @microsoft/applicationinsights-web, @microsoft/ccf-database, @microsoft/ccf-ledger-parser, @microsoft/scitt-wasm, @monaco-editor/react, @playwright/test, @sqlite.org/sqlite-wasm, @tanstack/react-query, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @types/jsrsasign, @types/node, @types/react, @types/react-dom, @types/react-router-dom, @vitejs/plugin-react, buffer, cbor2, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, js-base64, jsdom, jsrsasign, react, react-dom, react-markdown, react-router-dom, remark-gfm, rimraf, sharp, typescript, typescript-eslint, vite, vite-plugin-pwa, vitest, workbox-window
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/ccf-database/src/index.ts, packages/ledger-parser/src/index.ts, src/components/chat/index.ts, src/components/governance/index.ts

## Setup and usage

- Usage: 1. Upload ledger files:
- Usage: - Option 1: drag and drop CCF ledger files that you already obtained, find sample files in the e2e tests folder
- Usage: - Option 2: backup CCF ledger to Azure File Share and provide a SAS token in the import dialog
- Usage: - Option 3: download files from a known Microsoft's Signing Transparency ledger, i.e. provide a known domain name in the import dialog.
- Usage: - Option 4: click **Load sample ledger** on the welcome screen to import a small bundled sample (public/samples/ledger_1-14.committed) and explore the app immediately
- Usage: 2. Verify ledger integrity after importing the files
- Usage: 3. Explore transactions, key-value operations, and statistics. Find specific transactions and analyze patterns.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Azure-Ledger-Explorer/blob/main/README.md
- README SHA: 3dc70ec319c13fbd5beb9db94a70671fdcebfce2
- Manifests: package.json, packages/ccf-database/package.json, packages/ledger-parser/package.json, packages/scitt-wasm/package.json
- Sampled source files: packages/ccf-database/src/index.ts, packages/ledger-parser/src/index.ts, src/components/chat/index.ts, src/components/governance/index.ts
- Git tree state: captured
- Evidence fingerprint: 815143f88180cb3ff1a427af42ef9e68161b285cf43bb2f7fd8d7d1266a1ec7c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
