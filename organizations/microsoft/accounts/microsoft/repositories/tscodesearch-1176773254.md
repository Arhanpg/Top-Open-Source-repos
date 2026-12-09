# microsoft/tscodesearch

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/tscodesearch](https://github.com/microsoft/tscodesearch)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/tscodesearch/blob/main/README.md)
- README blob SHA: c356a65dc7b37217f961e359931f119736d65605
- README bytes captured: 20967
- README truncated at capture limit: False
- Repository ID: 1176773254
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Code search MCP wrapper for Typesense

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:43:25+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/microsoft/tscodesearch cd Windows 11 (or Linux/macOS

### README headings

- codesearch
- Installation
- GitHub Copilot and VS Code Chat
- Prerequisites
- One-time setup
- Adding roots
- Daemon management
- Keeping the index up to date
- From MCP clients
- From the command line
- Running tests
- Named Windows daemon
- Direct CLI usage
- Management API via curl
- Read key/port from config.json -- never hard-code
- Standalone search CLI (`scripts/search.py`)
- AST queries without a daemon (`uv run --no-sync python -m query`)
- AST query modes
- Architecture
- Two-layer search
- Process topology
- File map
- Backend schema
- config.json

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> git clone https://github.com/microsoft/tscodesearch cd

### Technology and requirements: Prerequisites

> Windows 11 (or Linux/macOS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 969,496 |
| TypeScript | 150,325 |
| JavaScript | 77,504 |
| C# | 1,863 |
| Batchfile | 1,810 |
| Shell | 303 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: mcp, pathspec, pillow, pystray, tantivy, tree-sitter, tree-sitter-c-sharp, tree-sitter-cpp, tree-sitter-javascript, tree-sitter-python, tree-sitter-rust, tree-sitter-sql, tree-sitter-typescript, watchdog
- tscodesearch.sln (capture: captured)
- vscode-codesearch/package.json (capture: captured) — dependency clues: @types/node, @types/vscode, @vscode/vsce, tsx, typescript
- sample/root1/Sample.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 4
- Forks at capture: 3
- Last updated: 2026-11-07T22:41:08Z
- Last pushed: 2026-11-30T22:45:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/tscodesearch)
- [README](https://github.com/microsoft/tscodesearch/blob/main/README.md)
- [Issues](https://github.com/microsoft/tscodesearch/issues)
- [Releases](https://github.com/microsoft/tscodesearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
