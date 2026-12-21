# aws-samples/sample-s3-hybrid-cache

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-hybrid-cache](https://github.com/aws-samples/sample-s3-hybrid-cache)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-hybrid-cache/blob/main/README.md)
- README blob SHA: ee4776a5ee741db34bd580df1267ae7e56cbd8f7
- README bytes captured: 32970
- README truncated at capture limit: False
- Repository ID: 1166732039
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A highly available, transparent S3 proxy with intelligent multi-tier caching on shared storage, streaming architecture, and comprehensive observability

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T00:53:45+00:00

### Short excerpt (up to 300 words)

> The quickest way to ┌──────────────────────┐ ┌───────────────────────┐ ┌─────────────────────┐ │ **Traffic in transit**: SigV4

### README headings

- Hybrid Cache for Amazon S3
- The problem
- The solution
- Benefits
- Documentation
- Quick start
- Option 1: download a prebuilt binary (Linux, x86_64 or aarch64, glibc 2.34 or newer).
- From https://github.com/aws-samples/sample-s3-hybrid-cache/releases/latest
- download s3-proxy-x86_64-linux or s3-proxy-aarch64-linux, plus SHA256SUMS, into an empty directory.
- Option 2: clone and build from source
- Write a minimal proxy_only config
- Start the proxy on port 3128 (no sudo required). It listens on all interfaces,
- so block 3128 at the host firewall if other hosts can reach this machine.
- Option 1: ./s3-proxy -c ./config/quickstart.yaml
- Option 2:
- In another shell, route the AWS CLI through the proxy
- Architecture
- Security
- Performance
- Single-client throughput testing
- Multi-client request time and efficiency testing
- Write-order file cost
- Single-proxy bandwidth ceiling
- FAQ
- Author
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The quickest way to

### Architecture and design: Architecture

> ┌──────────────────────┐ ┌───────────────────────┐ ┌─────────────────────┐ │

### Limitations and security: Security

> **Traffic in transit**: SigV4

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 18,525,482 |
| Shell | 944,430 |
| Python | 33,964 |
| Dockerfile | 1,391 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: async-trait, blake3, bytes, chrono, clap, dashmap, fastrand, filetime, fs4, futures, gethostname, hex, hickory-resolver, hostname, http-body, http-body-util, httpdate, hyper, hyper-util, if-addrs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 48
- Forks at capture: 12
- Last updated: 2026-12-18T07:10:42Z
- Last pushed: 2026-12-17T16:26:03Z
- Topics: cache, cache-storage, hybrid, s3, s3-compatible, s3-compatible-storage, storage

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-hybrid-cache)
- [README](https://github.com/aws-samples/sample-s3-hybrid-cache/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-hybrid-cache/issues)
- [Releases](https://github.com/aws-samples/sample-s3-hybrid-cache/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
