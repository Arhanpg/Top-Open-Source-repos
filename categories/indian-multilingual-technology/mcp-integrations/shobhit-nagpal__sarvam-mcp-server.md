---
repository: Shobhit-Nagpal/sarvam-mcp-server
url: https://github.com/Shobhit-Nagpal/sarvam-mcp-server
category: indian-multilingual-technology
subcategory: mcp-integrations
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, package.json, LICENSE and TypeScript source file layout inspected
---

# Shobhit-Nagpal/sarvam-mcp-server

**GitHub:** [https://github.com/Shobhit-Nagpal/sarvam-mcp-server](https://github.com/Shobhit-Nagpal/sarvam-mcp-server)  
**Category:** Indian-language and multilingual technology / MCP integrations  
**Default branch:** `main`  
**Audit status:** Manual static review of the documented tool surface, Node package manifest and license. No MCP client session or live API request was run.

## Technology stack

- **Runtime/language:** Node.js with TypeScript; package uses ES modules.
- **MCP:** Official Model Context Protocol TypeScript SDK (`@modelcontextprotocol/sdk`).
- **Sarvam API client:** `sarvamai` JavaScript SDK dependency.
- **Validation:** Zod.
- **Build:** TypeScript compiler; `npm run build` compiles to `dist/index.js`; `npm start` runs the compiled server.
- **Distribution:** npm package `sarvam-mcp-server`; Docker image is documented in the README.
- **License:** MIT.

## Core features

- Exposes language identification for text and script, including examples such as `en-IN`, `hi-IN`, Latin and Devanagari.
- Provides text analytics with a list of user-supplied questions.
- Supports text translation with source/target language codes and optional speaker gender, mode, model and script controls.
- Supports transliteration between scripts with optional numeral formatting and spoken-form options.
- Can be installed through npm or configured as a Docker-backed MCP server.
- Requires a Sarvam API key in `SARVAM_API_KEY` for hosted API calls.

## Why and how it is useful

This repository is useful as a Node/TypeScript example of exposing Sarvam's Indic text-processing APIs through MCP. It can be integrated with MCP-capable desktop or coding-agent clients to provide language identification, translation, transliteration and text analytics without embedding API-specific request handling in each client.

## Evidence and verification status

- [Upstream README](https://github.com/Shobhit-Nagpal/sarvam-mcp-server/blob/main/README.md)
- [package.json](https://github.com/Shobhit-Nagpal/sarvam-mcp-server/blob/main/package.json)
- [LICENSE](https://github.com/Shobhit-Nagpal/sarvam-mcp-server/blob/main/LICENSE)
- Verified: runtime/build dependencies, npm package name, tool descriptions, configuration path, API-key requirement and MIT license.
- **Maintenance / API caveat:** This is an independent implementation rather than the current official Sarvam MCP project. Compare its API endpoint and tool definitions against current Sarvam docs before adopting; hosted model availability and parameter semantics may change.
- Not verified: TypeScript build, npm publication state, Docker image provenance, actual MCP protocol handshake, API request correctness or production security.
