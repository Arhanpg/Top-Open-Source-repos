# microsoft/rust_win_etw

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/rust_win_etw](https://github.com/microsoft/rust_win_etw)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/rust_win_etw/blob/main/README.md)
- README blob SHA: 664252745e6da1e96894d76fdfec2c96611ddae0
- README bytes captured: 9854
- README truncated at capture limit: False
- Repository ID: 273286273
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Allows Rust code to log events to ETW

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:26:28+00:00

### Short excerpt (up to 300 words)

> Add these dependencies to

### README headings

- Rust support for Event Tracing for Windows (ETW)
- How to create and use an event provider
- Add crate dependencies
- Define the event provider and its events
- Specify your provider name
- Generate a GUID for your event provider
- Add events to your provider
- Create an instance of the event provider
- Call event methods to report events
- Supported field types
- How to capture and view events
- Ideas for improvement
- References
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Add crate dependencies

> Add these dependencies to

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 157,411 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- win_etw_logger/Cargo.toml (capture: captured) — dependency clues: log, win_etw_macros, win_etw_metadata, win_etw_provider
- win_etw_macros/Cargo.toml (capture: captured) — dependency clues: proc-macro2, quote, sha1_smol, syn, uuid, win_etw_metadata
- win_etw_metadata/Cargo.toml (capture: captured) — dependency clues: bitflags
- win_etw_provider/Cargo.toml (capture: captured) — dependency clues: uuid, widestring, win_etw_metadata, zerocopy
- win_etw_tracing/Cargo.toml (capture: captured) — dependency clues: anyhow, bytes, tracing, tracing-log, tracing-subscriber, uuid, win_etw_metadata, win_etw_provider

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 136
- Forks at capture: 40
- Last updated: 2026-11-24T04:11:45Z
- Last pushed: 2026-11-11T02:15:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/rust_win_etw)
- [README](https://github.com/microsoft/rust_win_etw/blob/main/README.md)
- [Issues](https://github.com/microsoft/rust_win_etw/issues)
- [Releases](https://github.com/microsoft/rust_win_etw/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
