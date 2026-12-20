# GoogleCloudPlatform/knowledge-compiler

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/main/README.md)
- README blob SHA: 20c7208e82a3cd30b84a5b2e17cc45b9c451a099
- README bytes captured: 45724
- README truncated at capture limit: False
- Repository ID: 1445864628
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Give AI coding agents persistent, local memory across sessions: compile decks, PDFs, docs, and chats into an OKF v0.3 Markdown wiki and 3D WebGL graph.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T22:08:04+00:00

### Short excerpt (up to 300 words)

> Turn slide decks, PDFs, **Prerequisites**: Python >= 3.10 Every compiled vault maintains **Troubleshooting**: Run vault-lint --fix

### README headings

- How It Helps in Day-to-Day Work
- Quick Start (60-Second Walkthrough)
- Option 1: Install in Antigravity (Recommended, 1 Command)
- Option 2: Other AI Coding Agents (Gemini CLI, Claude Code, Cursor, Copilot, Codex, OpenCode, Hermes &amp; OpenClaw)
- Option 3: Standalone CLI, Universal Installer (`kc-install-plugin`), or CI
- 1. Explore the Included 21-Note OKF v0.3 Starter Vault
- Audit strict OKF v0.3 conformance, links, and footnotes
- Query with zero-index-file Okapi BM25 ranking (no .sqlite files)
- Launch the 60 FPS 2D/3D WebGL Workbench (http://127.0.0.1:8765)
- 2. Initialize Your Vault &amp; Sync Across All Local Agents
- Scaffold a fresh OKF v0.3 vault (bundle root '.', concepts in wiki/)
- Extract a deck, PDF, Office doc, or URL into raw/ (SHA-256 cached)
- Upgrade an OKF v0.2 vault (index.md, log.md, x-kc-* keys, wiki/**/index.md)
- Optional: rewrite legacy [[wikilinks]] to portable OKF v0.3 .md links
- Install into ~/.gemini/config/plugins/knowledge-compiler and link detected agents
- (Cursor/Codex/Copilot/OpenCode/Gemini -> ~/.agents/skills;
- Claude Code -> ~/.claude/skills; Hermes -> ~/.hermes/skills;
- OpenClaw -> ~/.openclaw/skills)
- Or link every cross-agent skill directory unconditionally:
- kc-install-plugin --agents all
- Optional: enable Git sync & WikiSkill hooks in the Antigravity plugin
- Compile Once, Consume Anywhere
- Interactive 60 FPS WebGL Workbench
- 4-Layer OKF v0.3 Vault Architecture
- 10 Portable Agent Skills and CLI
- Using with AI Coding Agents and CI
- Reproducible Graph Benchmarks
- Optional Opt-In MCP Server
- Local-First Privacy and Offline Proof
- Stability, Troubleshooting, Contributing and Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Turn slide decks, PDFs,

### Getting started and usage: Quick Start (60-Second Walkthrough)

> **Prerequisites**: Python >= 3.10

### Architecture and design: 4-Layer OKF v0.3 Vault Architecture

> Every compiled vault maintains

### Limitations and security: Stability, Troubleshooting, Contributing and Security

> **Troubleshooting**: Run vault-lint --fix

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,389,178 |
| JavaScript | 24,583 |
| HCL | 19,836 |
| Makefile | 2,473 |
| Dockerfile | 1,552 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: openpyxl, pypdf, pytest, python-docx, python-pptx, pyyaml
- deploy/cloudrun-mcp/Dockerfile (capture: captured)
- deploy/cloudrun-mcp/requirements.txt (capture: captured) — dependency clues: PyJWT, PyYAML, google-cloud-storage

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 417
- Forks at capture: 24
- Last updated: 2026-12-19T17:48:11Z
- Last pushed: 2026-12-19T11:40:10Z
- Topics: agent-memory, agent-skills, ai-agents, antigravity, gemini-cli, knowledge-base, knowledge-graph, llm-wiki, markdown, obsidian, okf, open-knowledge-format, python, webgl, wikiskill

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/knowledge-compiler)
- [README](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/knowledge-compiler/issues)
- [Releases](https://github.com/GoogleCloudPlatform/knowledge-compiler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
