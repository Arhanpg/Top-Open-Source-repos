# NVIDIA/nvidia-mnccd

- Company: NVIDIA
- GitHub account: [https://github.com/NVIDIA](https://github.com/NVIDIA)
- Mapping status: verified
- Repository: [NVIDIA/nvidia-mnccd](https://github.com/NVIDIA/nvidia-mnccd)
- Default branch: main
- README: [Open upstream README](https://github.com/NVIDIA/nvidia-mnccd/blob/main/README.md)
- README blob SHA: 3e2122f6f92b415e2a2cd51592341aab73308e28
- README bytes captured: 18359
- README truncated at capture limit: False
- Repository ID: 1340731705
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A usermode daemon responsible for key/iv management across nodes and multi-node discovery.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-14T07:08:15+00:00

### Short excerpt (up to 300 words)

> /path/to/nvidia-mnccd --help NVML_HEADER_DIR=/usr/local/cuda-13.5/include cargo build **Debug

### README headings

- nvidia-mnccd
- Building nvidia-mnccd
- Example: CUDA 13.5 installed at /usr/local/cuda-13.5
- Without TLS-PSK (does not link OpenSSL)
- Without TLS-PSK (does not link OpenSSL)
- Running nvidia-mnccd
- server_name = "mnccd.example.com"  # optional; default is mnccd
- allowed_client_organizations = ["NVIDIA"]
- reload_interval_secs = 0  # optional; 0 = SIGHUP only, no periodic file check
- Usage summary
- From the repo (Cargo sets CARGO_MANIFEST_DIR; uses ./mnccd_config.toml)
- Default: TLS-PSK when [tls].mode is omitted; psk_identity and psk_key are still required
- Installed or copied binary: set config directory
- Skip NVLE setup on the leader
- Plain gRPC (no TLS)—must be set on every node in the cluster
- Manual background run (logs under /tmp; not for systemd)
- Privileges
- Production deployment
- Run package
- Starting the service
- Logging
- Only warnings and errors from MNCCD
- API documentation
- Contributions

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Usage summary

> /path/to/nvidia-mnccd --help

### Getting started and usage: Example: CUDA 13.5 installed at /usr/local/cuda-13.5

> NVML_HEADER_DIR=/usr/local/cuda-13.5/include cargo build **Debug

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 331,900 |
| Shell | 9,308 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: bindgen, clap, daemonize, futures, getrandom, hkdf, libc, libloading, local-ip-address, once_cell, openssl, prost, protox, rcgen, serde, sha2, thiserror, tokio, tokio-retry, tokio-rustls

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-12-02T02:34:14Z
- Last pushed: 2026-12-07T04:47:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/NVIDIA/nvidia-mnccd)
- [README](https://github.com/NVIDIA/nvidia-mnccd/blob/main/README.md)
- [Issues](https://github.com/NVIDIA/nvidia-mnccd/issues)
- [Releases](https://github.com/NVIDIA/nvidia-mnccd/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
