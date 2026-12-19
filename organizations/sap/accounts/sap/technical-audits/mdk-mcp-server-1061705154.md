# SAP/mdk-mcp-server

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/mdk-mcp-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:27:58+00:00

## Project purpose

This open-source server provides AI agents with comprehensive MDK knowledge and tools. By combining best practice guidelines, project-aware context information, templates for creating new projects, and access to the MDK CLI tools, the MDK MCP server transforms AI agents into MDK development experts.

## Why this project is used

Model Context Protocol (MCP) server for AI-assisted development ("vibe coding") of MDK applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @huggingface/transformers, @modelcontextprotocol/sdk, @octokit/rest, @sap-devx/app-studio-toolkit-types, @sap-ux/btp-utils, @sap-ux/feature-toggle, @sap-ux/telemetry, @sap/artifact-management, @sap/artifact-management-base, @sap/mdk-tools, @types/jest, @types/node, @types/xml2js, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, axios, dotenv, eslint, eslint-config-prettier, eslint-plugin-prettier, external-editor, i18next, os-name, prettier, tmp, ts-jest, typescript, xml2js, yo, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/telemetry/index.ts, src/artifact-management-wrapper.ts, src/cap-utils.ts

## Setup and usage

- Installation Steps: 1. Install node.js 24.11.1.
- Installation Steps: 2. To install the MDK MCP server, you have two options:
- Installation Steps: a. Use npm to install it from the public npmjs registry at @sap/mdk-mcp-server.
- Installation Steps: npm install -g @sap/mdk-mcp-server
- Installation Steps: b. Clone the open-source code repository at https://github.com/SAP/mdk-mcp-server, and use npm to install.
- Installation Steps: git clone https://github.com/SAP/mdk-mcp-server.git
- Installation Steps: npm i -g @sap/mdk-mcp-server@.
- Installation Steps: 3. Configure your MCP client (AI agent) to connect to the server. Note that configuration will vary depending on the AI agent used.

## Limitations and caveats

- Platform Support: The MDK MCP server supports the following platforms:
- Platform Support: - **macOS**: Apple Silicon (ARM64) only
- Platform Support: - ⚠️ **Note**: Intel Mac (x64) is **not supported** in v0.4.0+ due to onnxruntime-node ≥1.24 dropping darwin/x64 binaries
- Platform Support: - **Linux**: x64, ARM64, and other architectures
- Platform Support: - **Windows**: x64, ARM64
- Platform Support: If you're on an Intel Mac, you may need to:
- Platform Support: - Use Rosetta 2 to run the ARM64 version (performance may vary)
- Platform Support: - Or stay on an earlier version that uses onnxruntime-node <1.24

## Evidence and provenance

- README: https://github.com/SAP/mdk-mcp-server/blob/main/README.md
- README SHA: a50863df27bcca339e21ec03db54e8964ef6980e
- Manifests: package.json
- Sampled source files: src/index.ts, src/telemetry/index.ts, src/artifact-management-wrapper.ts, src/cap-utils.ts
- Git tree state: captured
- Evidence fingerprint: aa0247fbd5d8944ea6652025c67c545a774585f64636ccffcd4b0da5dbde1eae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
