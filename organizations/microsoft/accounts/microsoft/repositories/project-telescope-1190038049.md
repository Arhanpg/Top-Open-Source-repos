# microsoft/project-telescope

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/project-telescope](https://github.com/microsoft/project-telescope)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/project-telescope/blob/main/README.md)
- README blob SHA: 061ff254a6734f34f7c428cba81723f26b999e7b
- README bytes captured: 11465
- README truncated at capture limit: False
- Repository ID: 1190038049
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Local-first observability for AI agents

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T12:57:40+00:00

### Short excerpt (up to 300 words)

> ./install.sh

### README headings

- Project Telescope
- Install
- Windows
- macOS and Linux
- Download the archive for your platform
- Run the install script
- macOS only: Remove quarantine attribute from installed binaries
- Stability and expectations
- What you get
- Using the CLI
- MCP proxy
- Instrument all known MCP configs (Copilot, Claude Desktop, Cursor, VS Code)
- Undo and restore original configs
- Wrap any stdio-based MCP server
- Privacy and data
- Building collectors
- Collector SDK
- Minimal example
- Building the SDK from source
- Built-in collectors
- Canonical event types
- IPC protocol
- Platform support
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Run the install script

> ./install.sh

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 208,572 |
| PowerShell | 8,754 |
| Shell | 4,115 |
| C | 4,063 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- examples/hello_world/Cargo.toml (capture: captured) — dependency clues: anyhow, async-trait, chrono, serde_json, telescope-collector-sdk, tokio, uuid
- src/collectors/claude-code-jsonl/Cargo.toml (capture: captured) — dependency clues: anyhow, async-trait, chrono, dirs, serde, serde_json, telescope-collector-sdk, tokio, uuid
- src/collectors/copilot-jsonl/Cargo.toml (capture: captured) — dependency clues: anyhow, async-trait, chrono, dirs, serde, serde_json, telescope-collector-sdk, tokio, uuid
- src/collectors/heartbeat/Cargo.toml (capture: captured) — dependency clues: anyhow, async-trait, serde_json, telescope-collector-sdk, tokio, uuid
- src/crates/collector-sdk/Cargo.toml (capture: captured) — dependency clues: anyhow, async-trait, chrono, serde, serde_json, telescope-collector-types, tokio, tracing, tracing-subscriber

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 20
- Forks at capture: 5
- Last updated: 2026-10-15T16:39:55Z
- Last pushed: 2026-10-15T16:37:59Z
- Topics: ai, linux, macos, observability, windows

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/project-telescope)
- [README](https://github.com/microsoft/project-telescope/blob/main/README.md)
- [Issues](https://github.com/microsoft/project-telescope/issues)
- [Releases](https://github.com/microsoft/project-telescope/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
