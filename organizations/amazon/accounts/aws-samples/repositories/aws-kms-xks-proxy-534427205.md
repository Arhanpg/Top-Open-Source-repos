# aws-samples/aws-kms-xks-proxy

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-kms-xks-proxy](https://github.com/aws-samples/aws-kms-xks-proxy)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-kms-xks-proxy/blob/main/README.md)
- README blob SHA: c916194cf0a2615b09b040814030b263be188a37
- README bytes captured: 5879
- README truncated at capture limit: False
- Repository ID: 534427205
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS KMS External Keystore (XKS) Proxy reference implementation

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T19:47:54+00:00

### Short excerpt (up to 300 words)

> Build xks-proxy into a See CONTRIBUTING for more

### README headings

- aws-kms-xks-proxy
- Quick Start
- Access key ID must have between 20 and 30 characters. Valid characters are uppercase A-Z and 2-7
- Secret access key must have between 43 and 64 characters. Valid characters are a-z, A-Z, 0-9, /, +, and =
- Details
- Under the xks-axum directory
- Unit tests
- Under the xks-axum directory
- Generate [RPM](https://en.wikipedia.org/wiki/RPM_Package_Manager) for Centos Linux
- Under the root directory
- Install via RPM
- For example
- Configuration
- Manage `xks-proxy` as a systemd unit
- Show the backing file
- Display the status
- The default systemd unit configuration for xks-proxy can be found at /etc/systemd/system/xks-proxy.service.
- To override the configuration:
- To start xks-proxy
- To stop
- Display the system journal log
- Clean logs via `xks-proxy_cleanlogs.timer`
- Show the backing file for the timer
- Display the status of the cleaning service driven by the timer
- Display the status of the timer
- The default systemd unit configuration for the timer can be found at /etc/systemd/system/xks-proxy_cleanlogs.timer.
- To override the (default hourly timer) configuration:
- To start the timer
- Display the system journal log of the cleaning service
- Display the system journal log of the timer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> Build xks-proxy into a

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 412,114 |
| Shell | 3,609 |
| Makefile | 3,055 |
| Dockerfile | 1,525 |
| Polar | 1,404 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)
- xks-axum/Cargo.toml (capture: captured) — dependency clues: axum, axum-macros, axum-server, base64, bytes, chrono, const_format, deadpool, hex, http, http-body, hyper, lazy_static, oso, oso-derive, parking_lot, pkcs11, ring, rustls, rustls-pemfile
- xks-axum/rust-pkcs11/Cargo.toml (capture: captured) — dependency clues: hex, libloading, num-bigint, num-traits, serial_test, serial_test_derive

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 41
- Forks at capture: 13
- Last updated: 2026-05-20T14:23:50Z
- Last pushed: 2026-02-26T22:08:03Z
- Topics: aws, kms, xks

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-kms-xks-proxy)
- [README](https://github.com/aws-samples/aws-kms-xks-proxy/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-kms-xks-proxy/issues)
- [Releases](https://github.com/aws-samples/aws-kms-xks-proxy/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
