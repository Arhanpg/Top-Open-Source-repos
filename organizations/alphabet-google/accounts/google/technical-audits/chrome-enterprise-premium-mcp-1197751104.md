# google/chrome-enterprise-premium-mcp

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/chrome-enterprise-premium-mcp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:16:20+00:00

## Project purpose

A Model Context Protocol (MCP) server for Chrome Enterprise Premium (CEP). CEP extends Chrome's built-in security with Data Loss Prevention (DLP), real-time threat protection (phishing and malware scanning), and Context-Aware Access controls. This server exposes CEP's DLP rules, content detectors, connector policies, browser telemetry, and license management as MCP tools, so any MCP-compatible AI agent can inspect and configure a Chrome Enterprise environment.

## Why this project is used

Reference implementation for a Chrome Enterprise Premium MCP server

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @commitlint/cli, @commitlint/config-conventional, @dotenvx/dotenvx, @eslint/js, @google/chrome-enterprise-premium-mcp, @google/generative-ai, @modelcontextprotocol/sdk, axios, cheerio, eslint, eslint-config-prettier, eslint-plugin-jsdoc, eslint-plugin-license-header, eslint-plugin-n, eslint-plugin-prettier, esmock, express, google-adk, google-auth-library, googleapis, gray-matter, husky, js-yaml, lint-staged, mcp, open, prettier, prettier-plugin-packagejson, zod
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/util/credential/index.js, prompts/index.js, tools/index.js, lib/api/access_context_manager_client.js

## Setup and usage

- Quick start: Get up and running in less than 2 minutes using the bundled Google-managed OAuth client. No repository cloning required!

## Limitations and caveats

- Security & Blast Radius Warning: > **This server is an administrator-level interface to Chrome Enterprise Premium.**
- Security & Blast Radius Warning: > When you connect it to an MCP client, you can use natural-language prompts to:
- Security & Blast Radius Warning: > - **Create and modify DLP rules and content detectors.**
- Security & Blast Radius Warning: > - Change connector policies.
- Security & Blast Radius Warning: > - Force-install browser extensions onto every managed Chrome browser.
- Security & Blast Radius Warning: > - Enable Google Cloud APIs on your project.
- Security & Blast Radius Warning: > An attacker who plants hidden instructions in untrusted inputs—mail,
- Security & Blast Radius Warning: > documents, scraped pages, ticket bodies—can hijack the connected MCP

## Evidence and provenance

- README: https://github.com/google/chrome-enterprise-premium-mcp/blob/main/README.md
- README SHA: b2b7ae61c95f44aca7c2685567385e30f7f25fe7
- Manifests: package.json, adk/cep_agent/requirements.txt
- Sampled source files: lib/util/credential/index.js, prompts/index.js, tools/index.js, lib/api/access_context_manager_client.js
- Git tree state: captured
- Evidence fingerprint: 3350ff7890e9b0a257f4661d46e6db43b063777a23f91f16fcb6899a56b043bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
