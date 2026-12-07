# aws-samples/sample-agentic-news-investigator-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-news-investigator-bedrock](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock/blob/main/README.md)
- README blob SHA: c9d983408b720d94ae784db7ce49a550ebef0427
- README bytes captured: 17884
- README truncated at capture limit: False
- Repository ID: 1415982820
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:23:22+00:00

### Short excerpt (up to 300 words)

> In ten lines: 1. An AWS account with See SECURITY.md for how

### README headings

- Agentic news investigator on Amazon Bedrock: measuring LLM trading judgment with paper trading
- Architecture
- Leaderboard
- Repository layout
- Quickstart
- Prerequisites
- 1. Deploy the stack
- 2. Seed an arm
- 3. Run a worker
- Run as an identity holding the stack's WorkerPolicy (output WorkerPolicyArn), not as an
- administrator: it grants exactly what the worker needs (ops/README.md, "Credentials").
- 4. Open the dashboard
- 5. Read the letter
- Add an arm / plug in a model
- Run the bench
- Cost
- Third-party services and notices
- Security
- Documentation
- Development
- v2 / v3 (cd v2): Node ≥ 20, ESM, vitest. `build` is the typecheck; there is no linter.
- v1 (repo root): Rust workspace
- infra
- Licence
- Support

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> In ten lines: 1.

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See SECURITY.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,063,407 |
| Rust | 150,305 |
| JavaScript | 65,207 |
| Shell | 30,708 |
| CSS | 18,761 |
| Dockerfile | 4,137 |
| HTML | 3,734 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript, vitest
- v2/package.json (capture: captured) — dependency clues: @anthropic-ai/bedrock-sdk, @anthropic-ai/claude-agent-sdk, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-s3, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @modelcontextprotocol/sdk, @types/node, tsx, typescript, vite, vitest, zod
- crates/fin-core/Cargo.toml (capture: captured) — dependency clues: chrono, rust_decimal, serde, serde_json, thiserror, tracing-subscriber, ulid
- crates/fin-ingest/Cargo.toml (capture: captured) — dependency clues: aws-sdk-eventbridge, aws-sdk-s3, chrono, feed-rs, fin-core, fin-store, reqwest, serde_json, thiserror, tracing
- crates/fin-llm/Cargo.toml (capture: captured) — dependency clues: async-trait, aws-sdk-bedrockruntime, aws-smithy-types, fin-core, serde, serde_json, thiserror, tracing

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-10-21T21:55:50Z
- Last pushed: 2026-11-22T19:08:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock)
- [README](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-news-investigator-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
