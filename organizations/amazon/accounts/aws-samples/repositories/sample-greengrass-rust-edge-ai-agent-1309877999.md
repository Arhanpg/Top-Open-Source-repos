# aws-samples/sample-greengrass-rust-edge-ai-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-greengrass-rust-edge-ai-agent](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent/blob/main/README.md)
- README blob SHA: aa65b785836c211f4a90cd3a775ac18e19ab8a3b
- README bytes captured: 16516
- README truncated at capture limit: False
- Repository ID: 1309877999
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:15:15+00:00

### Short excerpt (up to 300 words)

> The AWS IoT Greengrass The following diagram shows An AWS account with

### README headings

- Build edge AI agents with the AWS IoT Greengrass Component SDK for Rust
- Overview
- Use case
- Architecture
- Choosing between the Python SDK and Rust SDK
- Edge component design
- Model selection for edge
- Cloud agent design
- Key design decisions
- Prerequisites
- Deploying
- To deploy the edge component
- To deploy the cloud stack
- To test with simulated fleet
- Seed 7 days of telemetry history so the agent has baselines
- Fire a synthetic escalation (multi-sensor correlation, 55% confidence)
- Clean up
- Run tests
- Rust unit and integration tests (no AWS or device needed)
- Python unit tests (mocked AWS services)
- Project structure
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The AWS IoT Greengrass

### Architecture and design: Architecture

> The following diagram shows

### Technology and requirements: Prerequisites

> An AWS account with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 71,707 |
| Python | 49,243 |
| Shell | 5,958 |
| Dockerfile | 2,471 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- cloud-stack/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs, pytest
- edge-component/Cargo.toml (capture: captured) — dependency clues: aws-greengrass-component-sdk, criterion, ort, serde, serde_json, sha2, time, tokio, tokio-test, tracing, tracing-subscriber
- edge-component/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-01T09:34:39Z
- Last pushed: 2026-11-02T14:53:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent)
- [README](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent/issues)
- [Releases](https://github.com/aws-samples/sample-greengrass-rust-edge-ai-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
