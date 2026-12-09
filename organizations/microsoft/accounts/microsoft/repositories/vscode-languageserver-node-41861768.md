# microsoft/vscode-languageserver-node

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/vscode-languageserver-node](https://github.com/microsoft/vscode-languageserver-node)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/vscode-languageserver-node/blob/main/README.md)
- README blob SHA: f12fc8661f451f4b28a950810111e84de2c74c72
- README bytes captured: 42825
- README truncated at capture limit: False
- Repository ID: 41861768
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Language server protocol implementation for VSCode. This allows implementing language services in JS/TS running on node.js

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:45:04+00:00

### Short excerpt (up to 300 words)

> support for request cancellation. Moved all libraries to Client: minimatch 11 declares

### README headings

- VSCode Language Server - Node
- Contributing
- History
- 3.18.7 Protocol, 10.0.2 JSON-RPC, 12.0.0 Client and 11.0.2 Server.
- Compatibility
- Bug fixes and improvements
- 3.18.6 Protocol, 10.0.1 JSON-RPC, 11.0.1 Client and 11.0.1 Server.
- Compatibility
- Bug fixes and improvements
- 3.18.5 Protocol, 10.0.0 JSON-RPC, 11.0.0 Client and 11.0.0 Server.
- Compatibility
- Bug fixes and improvements
- 3.18.4 Protocol, 9.0.3 JSON-RPC, 10.1.2 Client and 10.1.2 Server.
- 3.18.3 Protocol, 9.0.1 JSON-RPC, 10.1.1 Client and 10.1.1 Server.
- 3.18.1 Protocol, 9.0.0 JSON-RPC, 10.0.1 Client and 10.0.1 Server.
- 3.18.0 Protocol, 9.0.0 JSON-RPC, 10.0.0 Client and 10.0.0 Server.
- Protocol - new requests / notifications
- Protocol - new features
- Workspace edits — `workspace/applyEdit`, `textDocument/rename`, code actions
- Completion — `textDocument/completion` / `completionItem/resolve`
- Code action — `textDocument/codeAction` / `codeAction/resolve`
- Rename — `textDocument/rename` / `textDocument/prepareRename`
- Formatting — `textDocument/rangeFormatting`
- Diagnostics — `textDocument/publishDiagnostics` + pull (`textDocument/diagnostic`, `workspace/diagnostic`)
- Folding ranges — `textDocument/foldingRange`
- Semantic tokens — `textDocument/semanticTokens/*`
- Code lens — `textDocument/codeLens` / `codeLens/resolve`
- Window / messages
- Document filters / file watching — affects every request that uses a `DocumentSelector`
- Markdown content — affects every request that returns `MarkupContent`

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 2.0: A detailed description of the 2.0 version can be found [here](https://github.com/Microsoft/vscode-languageserver-protocol/blob/master/README.md). A summary of the changes:

> support for request cancellation.

### Features and capabilities: New Features

> Moved all libraries to

### Limitations and security: Compatibility

> Client: minimatch 11 declares

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,941,220 |
| JavaScript | 45,420 |
| Batchfile | 6,019 |
| HTML | 4,957 |
| Jupyter Notebook | 3,018 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @stylistic/eslint-plugin, @types/assert, @types/mocha, @types/node, assert, eslint, globals, http-server, mocha, node-polyfill-webpack-plugin, playwright, rimraf, shelljs, source-map-support, ts-json-schema-generator, typescript, typescript-eslint, webpack, webpack-cli
- client-node-tests/package.json (capture: captured) — dependency clues: @types/sinon, @types/vscode, @vscode/test-electron, find-process, glob, sinon, vscode-languageserver, vscode-uri
- client/package.json (capture: captured) — dependency clues: @types/semver, @types/vscode, minimatch, semver, vscode-languageserver-protocol, vscode-languageserver-textdocument
- jsonrpc/package.json (capture: captured) — dependency clues: @types/msgpack-lite, @types/node, msgpack-lite
- protocol/package.json (capture: captured) — dependency clues: vscode-jsonrpc, vscode-languageserver-types
- server/package.json (capture: captured) — dependency clues: vscode-languageserver-protocol, vscode-languageserver-textdocument

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1803
- Forks at capture: 435
- Last updated: 2026-12-05T07:57:12Z
- Last pushed: 2026-12-05T15:57:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/vscode-languageserver-node)
- [README](https://github.com/microsoft/vscode-languageserver-node/blob/main/README.md)
- [Issues](https://github.com/microsoft/vscode-languageserver-node/issues)
- [Releases](https://github.com/microsoft/vscode-languageserver-node/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
