# aws/bedrock-agentcore-sdk-rust

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/bedrock-agentcore-sdk-rust
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:22:04+00:00

## Project purpose

Host Rust agents on Amazon Bedrock AgentCore Runtime and use AgentCore Identity to get credentials for the services they call.

## Why this project is used

Rust SDK for transforming any AI agent into a production-ready application. Framework-agnostic primitives for runtime, authentication, and tools with AWS-managed infrastructure

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Just, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: async-stream, aws-config, aws-credential-types, aws-runtime, aws-sdk-bedrockagentcore, aws-sdk-bedrockagentcorecontrol, aws-sdk-cognitoidentityprovider, aws-smithy-async, aws-smithy-http-client, aws-smithy-mocks, aws-smithy-runtime, aws-smithy-runtime-api, aws-smithy-types, aws-types, axum, bedrock-agentcore, bytes, futures-core, futures-util, http, http-body, http-body-util, reqwest, serde, serde_json, sha2, strands, tokio, tower, tower-layer, tower-service, tracing, tracing-subscriber, uuid
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integration/src/lib.rs, src/identity/mod.rs, src/lib.rs, src/runtime/mod.rs

## Setup and usage

- Installation: The SDK requires Rust 1.94.1 or later. Create a binary crate for the quick start.
- Installation: cargo new --bin echo-agent
- Installation: Replace the [dependencies] section in Cargo.toml with the dependencies for the runtime quick start.
- Installation: bedrock-agentcore = { version = "0.1.0", default-features = false, features = ["runtime"] }
- Installation: tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
- Quick start: This handler echoes its input locally without AWS credentials. Save it as src/main.rs.
- Quick start: use bedrock_agentcore::{RequestContext, runtime::BedrockAgentCoreApp};
- Quick start: use serde_json::{Value, json};

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/bedrock-agentcore-sdk-rust/blob/main/README.md
- README SHA: 8e111d97cb3f3af75d8ef479e93e33b834fc3f98
- Manifests: Cargo.toml, integration/Cargo.toml, integration/Dockerfile
- Sampled source files: integration/src/lib.rs, src/identity/mod.rs, src/lib.rs, src/runtime/mod.rs
- Git tree state: captured
- Evidence fingerprint: ebebbc49f14075b174dbe7ba9c961a8951a2cb318a1bd228b765972c468805c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
