# aws-samples/s3logs-parquet

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/s3logs-parquet](https://github.com/aws-samples/s3logs-parquet)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/s3logs-parquet/blob/main/README.md)
- README blob SHA: 8858767ee3255618f390a7f84729d553c4590e49
- README bytes captured: 4792
- README truncated at capture limit: False
- Repository ID: 577761385
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Rust implementation for Amazon S3 server access log aggregate and transform to parquet

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:45:21+00:00

### Short excerpt (up to 300 words)

> Aggregate with customer defined curl --proto '=https' --tlsv1.2 x86_64 aarch64 See CONTRIBUTING for more

### README headings

- A Rust implementation for AWS S3 server access log Extract and Transform
- Features
- S3 Server Access Log Format
- Supported platforms
- Modules
- How to build
- Install Rust
- Build binary
- Environment settings
- Envroment that you DON'T want to change
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Aggregate with customer defined

### Getting started and usage: Install Rust

> curl --proto '=https' --tlsv1.2

### Technology and requirements: Supported platforms

> x86_64 aarch64

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 191,156 |
| Python | 9,964 |
| Shell | 1,638 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- s3log-lambda-aggregator/Cargo.toml (capture: captured) — dependency clues: aws_lambda_events, futures, lambda_runtime, s3logs, serde, serde_json, tokio, tracing, tracing-subscriber
- s3log-lambda-transformer/Cargo.toml (capture: captured) — dependency clues: aws_lambda_events, lambda_runtime, s3logs, serde, tokio, tracing, tracing-subscriber
- s3logd-stream/Cargo.toml (capture: captured) — dependency clues: arrow, arrow-schema, aws-config, aws-sdk-s3, aws-sdk-sqs, aws-smithy-types, aws_lambda_events, chrono, config, crossbeam, ctrlc, daemonize, env_logger, flexi_logger, futures, log, parquet, pcre2, rand, s3logs
- s3logd/Cargo.toml (capture: captured) — dependency clues: aws-config, aws-sdk-sqs, aws_lambda_events, config, ctrlc, daemonize, env_logger, flexi_logger, futures, log, s3logs, serde, serde_json, structopt, tokio, tracing
- s3logs/Cargo.toml (capture: captured) — dependency clues: arrow, aws-config, aws-sdk-s3, aws-smithy-http, chrono, concat-reader, config, env_logger, flate2, fs4, libc, log, memory-stats, parquet, pcre2, rand, regex, serde, serde_json, structopt

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 17
- Forks at capture: 3
- Last updated: 2025-05-19T09:21:44Z
- Last pushed: 2024-02-16T14:44:20Z
- Topics: parquet, rust, s3, server-access-log

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/s3logs-parquet)
- [README](https://github.com/aws-samples/s3logs-parquet/blob/main/README.md)
- [Issues](https://github.com/aws-samples/s3logs-parquet/issues)
- [Releases](https://github.com/aws-samples/s3logs-parquet/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
