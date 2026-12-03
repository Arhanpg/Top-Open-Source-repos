---
repository: farion1231/cc-switch
url: https://github.com/farion1231/cc-switch
category: ai-coding-software-engineering
subcategory: model-router-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, src-tauri/Cargo.toml and MIT LICENSE inspected
---

# farion1231/cc-switch

**GitHub:** [https://github.com/farion1231/cc-switch](https://github.com/farion1231/cc-switch)  
**Category:** AI coding and software engineering / model-provider and coding-agent configuration manager  
**Default branch:** `main`  
**Audit status:** Manual static review of the desktop app, Tauri/Rust backend, supported clients and license. No credentials were entered and no local agent configuration was changed.

## Technology stack

- **Desktop shell/backend:** Tauri 2 with Rust 2021 edition; `src-tauri/Cargo.toml` requires Rust 1.85.0.
- **Frontend:** React, TypeScript and Vite.
- **Package tooling:** pnpm 10.12.3 in the inspected manifest; version 4.0.47.
- **Configuration formats:** JSON, TOML and YAML support appears in the frontend/backend dependency set.
- **Native services:** SQLite, async networking, Tauri updater/dialog/process plugins and MCP client transports.
- **License:** MIT.

## Core features

- Central GUI for switching API providers across Claude Code, Claude Desktop, Codex, Gemini CLI, Grok Build, OpenCode, OpenClaw, Hermes Agent, Pi and other named clients.
- Manages model/provider endpoints and credentials without requiring users to hand-edit each tool's JSON/TOML/YAML config.
- Includes management for MCP servers, skills and prompts.
- README advertises one-click provider switching and support for Windows, macOS and Linux.
- Provides a Tauri desktop application with local configuration storage and release/update scripts.
- Includes test and type-check commands in the root package manifest.

## Why and how it is useful

CC Switch is useful for developers who work across multiple coding agents and model providers and want one interface to change endpoints, credentials and shared agent resources. It is a local configuration/control tool; it is not a model router service or inference engine that hosts models itself.

## Evidence and verification status

- [Upstream README](https://github.com/farion1231/cc-switch/blob/main/README.md)
- [Root package.json](https://github.com/farion1231/cc-switch/blob/main/package.json)
- [Tauri/Rust manifest](https://github.com/farion1231/cc-switch/blob/main/src-tauri/Cargo.toml)
- [LICENSE](https://github.com/farion1231/cc-switch/blob/main/LICENSE)
- Verified: package version, frontend/build framework, Rust version/dependencies, target clients, configuration-management scope and MIT license.
- **Credential caveat:** This app manages API keys/provider settings and agent configuration files. Review where credentials are stored, backup/sync behavior and the target agent's expected config format before making global changes.
- **Provider caveat:** Sponsored/relay providers mentioned in the README are third-party services; their pricing, security and policy are separate from CC Switch.
- Not verified: install, configuration migration safety, provider compatibility, secrets encryption, MCP behavior or API connection reliability.
