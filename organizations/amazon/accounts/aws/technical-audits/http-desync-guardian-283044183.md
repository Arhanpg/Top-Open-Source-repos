# aws/http-desync-guardian

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/http-desync-guardian
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:10:40+00:00

## Project purpose

Overview ========

## Why this project is used

Analyze HTTP requests to minimize risks of HTTP Desync attacks (precursor for HTTP request smuggling/splitting).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, C
- Frameworks/libraries: Unknown / not established
- Dependency names: criterion, lazy_static, smallvec, strum, strum_macros, yaml-rust
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/http_token_utils.rs, src/metrics.rs, src/raw_request_parser.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in http_desync_guardian we ask that you notify
- Security issue notifications: AWS Security via our vulnerability reporting page. Please do **not** create a public github issue.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/http-desync-guardian/blob/main/README.md
- README SHA: e62ac48883118dfbadeb6e3259cf906347e9e5bd
- Manifests: Cargo.toml
- Sampled source files: src/lib.rs, src/http_token_utils.rs, src/metrics.rs, src/raw_request_parser.rs
- Git tree state: captured
- Evidence fingerprint: 571176a6d3f65d35ce8511c627482e6bdaa7696ed5b208f30e3b312352773734

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
