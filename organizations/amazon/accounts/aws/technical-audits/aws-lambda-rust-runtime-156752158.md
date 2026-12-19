# aws/aws-lambda-rust-runtime

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-lambda-rust-runtime
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:57:20+00:00

## Project purpose

This package makes it easy to run AWS Lambda Functions written in Rust. This workspace includes multiple crates:

## Why this project is used

A Rust runtime for AWS Lambda

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Makefile, Shell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: async-stream, aws_lambda_events, axum-core, axum-extra, base64, bon, bytes, chrono, encoding_rs, flate2, futures-util, http, http-body, http-body-util, http-serde, hyper, hyper-util, lambda_runtime, lambda_runtime_api_client, log, maplit, mime, percent-encoding, pin-project-lite, query_map, reqwest, serde, serde_dynamo, serde_json, serde_urlencoded, serde_with, tokio, tokio-stream, tower, tracing, url
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda-events/src/custom_serde/mod.rs, lambda-events/src/encodings/mod.rs, lambda-events/src/event/activemq/mod.rs, lambda-events/src/event/alb/mod.rs

## Setup and usage

- Getting started: The easiest way to start writing Lambda functions with Rust is by using Cargo Lambda, a related project. Cargo Lambda is a Cargo plugin, or subcommand, that provides several commands to help you in your journey with Rust on AWS Lambda.
- Getting started: The preferred way to install Cargo Lambda is by using a package manager.
- Getting started: 1- Use Homebrew on MacOS:
- Getting started: brew tap cargo-lambda/cargo-lambda
- Getting started: brew install cargo-lambda
- Getting started: 2- Use Scoop on Windows:
- Getting started: scoop bucket add cargo-lambda https://github.com/cargo-lambda/scoop-cargo-lambda
- Getting started: scoop install cargo-lambda/cargo-lambda

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-lambda-rust-runtime/blob/main/README.md
- README SHA: 7b0cc9438bc4190ce6a13b416f0fdab6c9eeb219
- Manifests: Cargo.toml, Makefile, lambda-events/Cargo.toml, lambda-extension/Cargo.toml, lambda-http/Cargo.toml, lambda-integration-tests/Cargo.toml
- Sampled source files: lambda-events/src/custom_serde/mod.rs, lambda-events/src/encodings/mod.rs, lambda-events/src/event/activemq/mod.rs, lambda-events/src/event/alb/mod.rs
- Git tree state: captured
- Evidence fingerprint: b6d9120c31efeacf85fddf44e4f5f7debee0fdb62f4e07537f181e56e8769405

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
