# aws-samples/sample-pacer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pacer](https://github.com/aws-samples/sample-pacer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pacer/blob/main/README.md)
- README blob SHA: 3f21b77e51ef1c6a17bad221d8e051143b11a8e8
- README bytes captured: 4989
- README truncated at capture limit: False
- Repository ID: 1361626753
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Peer-Accelerated Cache with EFA Replication — a node-local, S3-compatible caching proxy for Amazon EKS, in Rust. Unmodified S3 clients (boto3, AWS CLI, s5cmd, PyTorch) read from their own node: RAM or NVMe locally, a peer's copy over EFA RDMA, a miss streamed from Amazon S3.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:58:38+00:00

### Short excerpt (up to 300 words)

> You need EKS 1.26+, See CONTRIBUTING.md, which also

### README headings

- PACER
- Quick start
- Documentation
- Contributing, security, license

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> You need EKS 1.26+,

### Limitations and security: Contributing, security, license

> See CONTRIBUTING.md, which also

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 3,177,322 |
| Go Template | 67,949 |
| Shell | 34,435 |
| Dockerfile | 4,265 |
| Makefile | 3,391 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- Dockerfile (capture: captured)
- Makefile (capture: captured)
- .devcontainer/Dockerfile (capture: captured)
- crates/pacer-backend/Cargo.toml (capture: captured) — dependency clues: anyhow, aws-config, aws-sdk-s3, bytes, thiserror, tokio, tracing
- crates/pacer-cache/Cargo.toml (capture: captured) — dependency clues: anyhow, bincode, bytes, crc32fast, foyer, foyer-storage, futures-core, libc, mixtrics, proptest, serde, tempfile, tokio, tracing

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 19
- Forks at capture: 1
- Last updated: 2026-11-17T00:50:16Z
- Last pushed: 2026-12-01T04:25:16Z
- Topics: amazon-s3, aws, caching-proxy, efa, eks, kubernetes, rdma, rust

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pacer)
- [README](https://github.com/aws-samples/sample-pacer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pacer/issues)
- [Releases](https://github.com/aws-samples/sample-pacer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
