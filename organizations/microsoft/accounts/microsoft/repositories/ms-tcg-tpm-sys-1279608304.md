# microsoft/ms-tcg-tpm-sys

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/ms-tcg-tpm-sys](https://github.com/microsoft/ms-tcg-tpm-sys)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/ms-tcg-tpm-sys/blob/main/README.md)
- README blob SHA: 1a1cb9103fab0733846e0ba082331240986c6ee4
- README bytes captured: 7946
- README truncated at capture limit: False
- Repository ID: 1279608304
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T09:26:53+00:00

### Short excerpt (up to 300 words)

> The following features are TrustedComputingGroup/TPM makes no guarantees

### README headings

- ms-tcg-tpm-sys
- Features
- Building
- SymCrypt
- Linux builds
- Windows builds
- Trying it out
- Cold init - manufactures a fresh nvmem blob on first run.
- Subsequent runs reload the existing nvmem blob (warm restart).
- Workspace layout
- Relationship to `tpm-rs`
- Versioning
- Supported TCG TPM versions
- Supported crypto backends
- Saved-state compatibility
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> The following features are

### Limitations and security: Saved-state compatibility

> TrustedComputingGroup/TPM makes no guarantees

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 103,605 |
| C | 49,027 |
| CMake | 8,954 |
| Shell | 5,589 |
| C++ | 4,812 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: bitfield-struct, cmake, fs-err, openssl-sys, postcard, serde, tracing
- test-harness/Cargo.toml (capture: captured) — dependency clues: getrandom, ms-tcg-tpm-sys, tracing, tracing-subscriber
- overrides/src/TpmConfiguration/CMakeLists.txt (capture: captured)
- overrides/src/TpmConfiguration/TpmVendorCommandHandlers/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 3
- Last updated: 2026-11-05T22:07:07Z
- Last pushed: 2026-12-01T15:44:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/ms-tcg-tpm-sys)
- [README](https://github.com/microsoft/ms-tcg-tpm-sys/blob/main/README.md)
- [Issues](https://github.com/microsoft/ms-tcg-tpm-sys/issues)
- [Releases](https://github.com/microsoft/ms-tcg-tpm-sys/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
