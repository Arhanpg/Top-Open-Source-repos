# microsoft/libsyncrpc

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/libsyncrpc](https://github.com/microsoft/libsyncrpc)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/libsyncrpc/blob/main/README.md)
- README blob SHA: f72f0b44c99d8cb9d84141d425ca91cda1a657a9
- README bytes captured: 5782
- README truncated at capture limit: False
- Repository ID: 873127331
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

synchronous RPC communication with callbacks for Node.js

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:06:40+00:00

### Short excerpt (up to 300 words)

> This is a NAPI-based NPM package that provides synchronous IPC/RPC using a simple line protocol. It uses NAPI-RS under the hood. See their site for

### README headings

- `@typescript/libsyncrpc`
- Example
- API
- SyncRpcChannel (exported class)
- Protocol
- SyncRpcChannel (constructor)
- SyncRpcChannel.prototype.requestSync (method)
- SyncRpcChannel.prototype.requestBinarySync (method)
- SyncRpcChannel.prototype.registerCallback (method)
- SyncRpcChannel.prototype.close (method)
- Building
- Benchmarking
- Developing
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: `@typescript/libsyncrpc`

> This is a NAPI-based NPM package that provides synchronous IPC/RPC using a simple line protocol. It uses NAPI-RS under the hood. See their site for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 30,007 |
| Rust | 11,454 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: libsyncrpc-connection, napi, napi-build, napi-derive
- package.json (capture: captured) — dependency clues: @napi-rs/cli, @suchipi/dtsmd, ava, msgpackr, tinybench
- crates/libsyncrpc-connection/Cargo.toml (capture: captured) — dependency clues: rmp
- npm/darwin-arm64/package.json (capture: captured)
- npm/darwin-x64/package.json (capture: captured)
- npm/linux-arm64-gnu/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 117
- Forks at capture: 1
- Last updated: 2026-11-07T20:28:59Z
- Last pushed: 2026-03-02T17:30:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/libsyncrpc)
- [README](https://github.com/microsoft/libsyncrpc/blob/main/README.md)
- [Issues](https://github.com/microsoft/libsyncrpc/issues)
- [Releases](https://github.com/microsoft/libsyncrpc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
