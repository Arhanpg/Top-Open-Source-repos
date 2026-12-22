# aws/aws-durable-execution-sdk-rust

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-durable-execution-sdk-rust
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:42:40+00:00

## Project purpose

A durable function is a Lambda function whose progress the service checkpoints as it runs. Each invocation ends when the handler suspends on a timer, an external signal, or the function timeout. The service then invokes the function again, and this SDK replays the recorded results instead of re-running the work that already completed. An orchestration that spans minutes or a month therefore fits in one ordinary async Rust function, and once the service records a step's result, replay returns that result without re-running the body.

## Why this project is used

AWS Durable Execution SDK for Rust

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Makefile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-config, aws-credential-types, aws-durable-execution-conformance-tests, aws-durable-execution-sdk, aws-sdk-cloudwatchlogs, aws-sdk-dynamodb, aws-sdk-eventbridge, aws-sdk-firehose, aws-sdk-lambda, aws-sdk-rdsdata, aws-sdk-redshiftdata, aws-sdk-s3, aws-sdk-sqs, aws-sigv4, aws-smithy-http-client, aws-smithy-mocks, aws-smithy-runtime-api, aws-smithy-types, ciborium, lambda_runtime, serde, serde_json, sha2, test-tracing, tokio, tracing, tracing-subscriber
- Build/package tools: Cargo manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: conformance/callback/callback_basic/src/main.rs, conformance/callback/callback_failure/src/main.rs, conformance/callback/callback_heartbeat_success/src/main.rs, conformance/callback/callback_heartbeat_timeout/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-durable-execution-sdk-rust/blob/main/README.md
- README SHA: 69f656f4bcba20bfdf85f7c6e174e8caf370ec49
- Manifests: Cargo.toml, Makefile, conformance/Cargo.toml, examples/Cargo.toml, telemetry-exporter/Cargo.toml, conformance/conformance_ext/pyproject.toml
- Sampled source files: conformance/callback/callback_basic/src/main.rs, conformance/callback/callback_failure/src/main.rs, conformance/callback/callback_heartbeat_success/src/main.rs, conformance/callback/callback_heartbeat_timeout/src/main.rs
- Git tree state: captured
- Evidence fingerprint: ea6922e040b5e187f2c351d133f147691b34cba7821b8ad1c0d372502d323953

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
