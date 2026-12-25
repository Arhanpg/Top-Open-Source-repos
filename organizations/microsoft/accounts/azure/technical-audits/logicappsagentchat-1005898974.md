# Azure/LogicAppsAgentChat

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/LogicAppsAgentChat
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:37:17+00:00

## Project purpose

A TypeScript SDK for building chat interfaces that connect to A2A (Agent-to-Agent) protocol agents. Available as both a library and an embeddable iframe widget.

## Why this project is used

A TypeScript SDK for building chat interfaces that connect to A2A (Agent-to-Agent) protocol agents. Available as both a library and an embeddable iframe widget.

## Core features

- 🚀 **Small bundle size**: ~45KB with React as peer dependency: 🚀 **Small bundle size**: ~45KB with React as peer dependency
  - Evidence: README.md#Core Features
- 📦 **Dual distribution**: NPM package + iframe embed: 📦 **Dual distribution**: NPM package + iframe embed
  - Evidence: README.md#Core Features
- 🎨 **Fully customizable**: CSS variables for runtime theming: 🎨 **Fully customizable**: CSS variables for runtime theming
  - Evidence: README.md#Core Features
- ⚛️ **React 19+ compatible**: Modern React applications: ⚛️ **React 19+ compatible**: Modern React applications
  - Evidence: README.md#Core Features
- ✅ **TypeScript**: Full type safety and IntelliSense: ✅ **TypeScript**: Full type safety and IntelliSense
  - Evidence: README.md#Core Features
- 🧪 **Well tested**: Comprehensive test suite with Vitest: 🧪 **Well tested**: Comprehensive test suite with Vitest
  - Evidence: README.md#Core Features
- 📝 **Markdown support**: Rich text formatting with syntax highlighting: 📝 **Markdown support**: Rich text formatting with syntax highlighting
  - Evidence: README.md#Chat Features
- 📎 **File uploads**: Built-in file attachment support with progress tracking: 📎 **File uploads**: Built-in file attachment support with progress tracking
  - Evidence: README.md#Chat Features
- 🏢 **Company branding**: Add your logo to the chat interface: 🏢 **Company branding**: Add your logo to the chat interface
  - Evidence: README.md#Chat Features
- 💬 **Multi-session**: Multiple concurrent conversations with sidebar UI: 💬 **Multi-session**: Multiple concurrent conversations with sidebar UI
  - Evidence: README.md#Chat Features
- 🔐 **Authentication**: Bearer, API Key, OAuth2, Cookie, and custom handlers: 🔐 **Authentication**: Bearer, API Key, OAuth2, Cookie, and custom handlers
  - Evidence: README.md#Chat Features
- 🌊 **Real-time streaming**: Server-Sent Events (SSE) for real-time agent responses: 🌊 **Real-time streaming**: Server-Sent Events (SSE) for real-time agent responses
  - Evidence: README.md#Chat Features
- 💾 **Chat history**: Client-side (IndexedDB) or server-side storage: 💾 **Chat history**: Client-side (IndexedDB) or server-side storage
  - Evidence: README.md#Chat Features
- 🔍 **Agent discovery**: Automatic agent card resolution: 🔍 **Agent discovery**: Automatic agent card resolution
  - Evidence: README.md#Chat Features

## Technology stack

- Languages: TypeScript, HTML, CSS, JavaScript, MDX
- Frameworks/libraries: Unknown / not established
- Dependency names: @changesets/cli, @docusaurus/core, @docusaurus/module-type-aliases, @docusaurus/preset-classic, @docusaurus/tsconfig, @docusaurus/types, @fluentui/react-components, @fluentui/react-icons, @mdx-js/react, @microsoft/logicAppsChat, @playwright/test, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/events, @types/node, @types/prismjs, @types/react, @types/react-dom, @vitejs/plugin-react, @vitest/coverage-v8, @vitest/ui, clsx, eventemitter3, husky, idb, immer, jsdom, lint-staged, marked, marked-highlight, msw, p-retry, postcss, postcss-modules, prettier, prism-react-renderer, prismjs, react, react-dom, tsup, turbo, typescript, vite, vite-bundle-analyzer, vite-plugin-mkcert, vitest, zod, zustand
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/a2a-core/src/api/index.ts, packages/a2a-core/src/chat/index.ts, packages/a2a-core/src/client/index.ts, packages/a2a-core/src/discovery/index.ts

## Setup and usage

- Installation: npm install @microsoft/a2achat-core
- Library Usage (React): import { ChatWidget } from '@microsoft/a2achat-core/react';
- Library Usage (React): import '@microsoft/a2achat-core/react/styles.css';
- Library Usage (React): agentCard="https://my-agent.example.com"
- Library Usage (React): auth={{ type: 'bearer', token: 'your-token' }}
- Library Usage (React): welcomeMessage="Hello! How can I help you today?"
- Library Usage (React): allowFileUpload={true}
- Library Usage (React): primaryText: '#ffffff',

## Limitations and caveats

- Security: The iframe validates postMessage origins against:
- Security: 1. Explicitly configured allowedOrigins
- Security: 2. Document referrer origin
- Security: 3. Current iframe origin
- Security: 4. Development origins (localhost)
- Security: Wildcard subdomain matching supported: *.example.com
- Security: src="https://your-domain.com/iframe.html?allowedOrigins=https://app.example.com,https://*.example.com"
- 🔒 Security: For security issues, please see SECURITY.md for reporting guidelines.

## Evidence and provenance

- README: https://github.com/Azure/LogicAppsAgentChat/blob/main/README.md
- README SHA: de70833261c0d8e9fc879900681e644142f9835c
- Manifests: package.json, apps/docs-site/package.json, apps/iframe-app/package.json, packages/a2a-core/package.json
- Sampled source files: packages/a2a-core/src/api/index.ts, packages/a2a-core/src/chat/index.ts, packages/a2a-core/src/client/index.ts, packages/a2a-core/src/discovery/index.ts
- Git tree state: captured
- Evidence fingerprint: a6cfe2cfc675da601f00944f35f8beddd240f921f12f3ae03b1031629ee25acd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
