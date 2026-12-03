---
repository: openai/codex
url: https://github.com/openai/codex
category: ai-coding-software-engineering
subcategory: coding-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, root package.json, codex-rs/Cargo.toml and Apache-2.0 LICENSE inspected
---

# openai/codex

**GitHub:** [https://github.com/openai/codex](https://github.com/openai/codex)  
**Category:** AI coding and software engineering / coding agents  
**Default branch:** `main`  
**Audit status:** Manual static review of the CLI, Rust workspace architecture, developer tooling and license. No Codex installation, model request or local code-execution session was run.

## Technology stack

- **Primary implementation:** Rust workspace using the Rust 2024 edition.
- **CLI / distribution:** Native platform binaries, plus npm and Homebrew installation routes documented in the README.
- **Workspace scale:** `codex-rs/Cargo.toml` defines a large multi-crate workspace, including CLI, core, app-server, protocol, tools, skills, MCP, plugin host, sandboxing, exec-server, model-provider and telemetry components.
- **Sandbox / process execution:** Workspace contains Linux and Windows sandbox/service components and execution-policy crates.
- **Repository maintenance tooling:** Root package uses pnpm; package manifest declares Node.js 24.22.1+ and pnpm 10.34.5+ for repo scripts.
- **License:** Apache-2.0.

## Core features

- Local terminal coding agent that can inspect repositories, edit files and run development commands.
- Provides CLI, TUI, app-server protocols and client integrations.
- Includes model-provider, tools, MCP, skills and plugin-host components in the Rust workspace.
- Contains sandboxing, command-execution and policy-related components for controlling local tool execution.
- README documents use through ChatGPT sign-in or an API key, and points users to IDE, desktop and cloud Codex experiences separately.
- Supports automation/non-interactive workflows through its CLI documentation.

## Why and how it is useful

Codex is useful for repository-level software engineering tasks where an agent needs to inspect code, make edits, execute checks and work through a controlled local tool environment. The public repository provides the CLI and much of its runtime infrastructure; the hosted Codex experiences and account entitlements are separate product surfaces.

## Evidence and verification status

- [Upstream README](https://github.com/openai/codex/blob/main/README.md)
- [Root package manifest](https://github.com/openai/codex/blob/main/package.json)
- [Rust workspace manifest](https://github.com/openai/codex/blob/main/codex-rs/Cargo.toml)
- [LICENSE](https://github.com/openai/codex/blob/main/LICENSE)
- Verified: installation routes, Rust 2024 workspace, major runtime modules, Node/pnpm repository tooling and Apache-2.0 license.
- **Runtime caveat:** Node/pnpm versions in root `package.json` are for repository tooling and should not be misread as the runtime requirement for an installed native Codex CLI binary.
- **Product boundary:** The README distinguishes local Codex CLI, IDE integration, desktop app and cloud Codex Web. Their data flows, access controls and account requirements are not identical.
- **Security caveat:** A local coding agent may execute commands and edit a working tree. Review sandbox and approval settings before granting broad filesystem, network or credential access.
- Not verified: binary installation, sandbox escape resistance, model quality, API usage limits, execution reliability, latency or production suitability.
