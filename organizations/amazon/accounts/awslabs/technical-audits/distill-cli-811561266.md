# awslabs/distill-cli

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/distill-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:16:27+00:00

## Project purpose

The Distill CLI uses Amazon Transcribe and Amazon Bedrock to create summaries of your audio recordings (e.g., meetings, podcasts, etc.) directly from the command line. It is based on the open source tool: Amazon Bedrock Audio Summarizer.

## Why this project is used

The Distill CLI uses Amazon Transcribe and Amazon Bedrock to create summaries of your audio recordings (e.g., meetings, podcasts, etc.) directly from the command line. It is based on the open source tool: Amazon Bedrock Audio Summarizer.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, aws-config, aws-sdk-bedrockruntime, aws-sdk-s3, aws-sdk-transcribe, aws-types, clap, config, console, dialoguer, docx-rs, env_logger, infer, log, reqwest, serde_json, shellexpand, spinoff, tokio, uuid
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.rs, src/summarize.rs, src/transcribe.rs

## Setup and usage

- Usage: Once installed, it's easy to use the Distill CLI. Each operation starts with:
- Usage: ./target/release/distill-cli [arguments]
- Usage: Here's a simple example. By default, the Distill CLI will print the summary to terminal unless otherwise specified:
- Usage: ./target/release/distill-cli -i meeting.m4a
- Usage: You'll see something similar to the following:
- Usage: $ ./target/release/distill-cli -i meeting.m4a
- Usage: 🧙 Welcome to Distill CLI
- Usage: ✔ Choose a destination S3 bucket for your audio file · mys3bucket

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/distill-cli/blob/main/README.md
- README SHA: 900838ee5717fd5678aec1aa118143e875d1a2df
- Manifests: Cargo.toml
- Sampled source files: src/main.rs, src/summarize.rs, src/transcribe.rs
- Git tree state: captured
- Evidence fingerprint: 505efb2a141be5e0b99b456ef8df58d07515d2e9d11896748d46753dc321c93c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
