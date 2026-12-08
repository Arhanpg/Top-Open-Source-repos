# microsoft/scitt-verifier

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/scitt-verifier](https://github.com/microsoft/scitt-verifier)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/scitt-verifier/blob/main/README.md)
- README blob SHA: 0ff1aa564274471615c26be17b08c8b2793b58e9
- README bytes captured: 12967
- README truncated at capture limit: False
- Repository ID: 1324793388
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Offline CLI for verifying SCITT transparent statements and CCF receipts.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:12:10+00:00

### Short excerpt (up to 300 words)

> Download a binary from

### README headings

- scitt-verifier
- Install
- Quick start: statement and policy
- Trust material: local or acquired
- Optional artifact binding
- Optional resource adapters
- Guarantees and limits
- Supported receipt schemes
- Exit codes and verdicts
- Pipeline use
- Documentation and layout
- Contributing and licence

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> Download a binary from

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 1,744,316 |
| JavaScript | 70,269 |
| Python | 54,304 |
| HTML | 45,739 |
| PowerShell | 7,681 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- adapters/amd-snp-device/Cargo.toml (capture: captured) — dependency clues: scitt-policy, serde_json, tav-caci, tav-crypto
- adapters/azure-attestation/Cargo.toml (capture: captured) — dependency clues: scitt-receipt, serde, serde_json, tav-caci, tav-crypto
- adapters/azure-confidential-ledger/Cargo.toml (capture: captured) — dependency clues: scitt-receipt, tav-caci, tav-crypto
- adapters/image-reproduction/Cargo.toml (capture: captured) — dependency clues: scitt-policy, scitt-receipt, serde_json
- crates/scitt-network/Cargo.toml (capture: captured) — dependency clues: rustls, rustls-graviola, rustls-pki-types, scitt-receipt, serde_json, ureq, webpki-roots

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 5
- Last updated: 2026-11-04T23:17:05Z
- Last pushed: 2026-12-02T23:33:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/scitt-verifier)
- [README](https://github.com/microsoft/scitt-verifier/blob/main/README.md)
- [Issues](https://github.com/microsoft/scitt-verifier/issues)
- [Releases](https://github.com/microsoft/scitt-verifier/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
