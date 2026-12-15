# GoogleCloudPlatform/knowledge-compiler

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/knowledge-compiler](https://github.com/GoogleCloudPlatform/knowledge-compiler)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/knowledge-compiler/blob/main/README.md)
- README blob SHA: 7e4315d9c118e822785d7cf2366ba5c268ee8b28
- README bytes captured: 37716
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
- Captured: 2026-12-15T09:05:00+00:00

### Short excerpt (up to 300 words)

> Turn slide decks, PDFs, **Prerequisites**: Python >= 3.10 Every compiled vault maintains **Troubleshooting**: Run vault-lint --fix

### README headings

- How It Helps in Day-to-Day Work
- Quick Start (60-Second Walkthrough)
- Option 1: Install in Antigravity (Recommended, 1 Command)
- Option 2: Standalone CLI, CI, or Other Coding Agents
- 1. Explore the Included 21-Note OKF v0.3 Starter Vault
- Audit strict OKF v0.3 conformance, relative Markdown links, [[wikilinks]], and footnotes
- Query with zero-index-file Okapi BM25 ranking (no .sqlite files created)
- Launch the 60 FPS 2D/3D WebGL Workbench & inline Mermaid/table Reader (http://127.0.0.1:8765)
- 2. Initialize or Upgrade Your Own Knowledge Vault
- Scaffold a fresh OKF v0.3 vault (bundle root '.', compiled concepts in wiki/)
- Extract a slide deck, PDF, Office doc, or web page into raw/ (with SHA-256 caching)
- Upgrade an existing OKF v0.2 vault (index.md, log.md, bundle paths, x-kc-* keys, wiki/**/index.md)
- Optional: convert legacy Obsidian [[wikilinks]] into portable OKF v0.3 relative Markdown links
- Optional: install portable skills & enable opt-in Git sync hooks for non-Marketplace setups
- Compile Once, Consume Anywhere
- Interactive 60 FPS WebGL Workbench
- 4-Layer OKF v0.3 Vault Architecture
- 10 Portable Agent Skills and CLI
- Using with AI Coding Agents and CI
- Reproducible Graph Benchmarks
- Optional Opt-In MCP Server
- Local-First Privacy and Offline Proof
- Stability, Troubleshooting, Contributing and Security
- Release History
- **v1.4.3** (`Latest`)
- **v1.4.2**
- **v1.4.1**
- **v1.4.0**
- **v1.3.2**
- **v1.3.1**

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
| Python | 2,224,723 |
| JavaScript | 24,583 |
| HCL | 19,836 |
| Makefile | 1,883 |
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
- Stars at capture: 297
- Forks at capture: 21
- Last updated: 2026-12-13T11:33:03Z
- Last pushed: 2026-12-11T21:02:02Z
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
