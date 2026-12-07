# aws-samples/sample-agent-trace-exporter

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-trace-exporter](https://github.com/aws-samples/sample-agent-trace-exporter)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-trace-exporter/blob/main/README.md)
- README blob SHA: f1b7d7a8fa0fc4ec6d8d271e61a1129492acfbed
- README bytes captured: 15547
- README truncated at capture limit: False
- Repository ID: 1303144916
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:52:46+00:00

### Short excerpt (up to 300 words)

> uv sync --all-extras --refresh CloudWatch Logs (aws/spans) │ Python 3.13+ AWS CDK See CONTRIBUTING for more

### README headings

- ac-trace-exporter
- Architecture
- Integration Architecture
- Why Firehose? (vs Direct Lambda Subscription)
- Project Structure
- Configuration
- Environment Variables (Lambda)
- CDK Context Values
- Configuring Multiple OTLP Endpoints
- Deployment
- Prerequisites
- Install Dependencies
- Deploy
- Option A: Multiple endpoints (preferred)
- Option B: Single endpoint (legacy)
- Filtering Spans
- Default — only BedrockAgentCore spans
- No filter — allow all traces
- Filter by service name
- Filter by service name (multiple values)
- Filter by tenant ID (from W3C baggage propagation)
- How It Works
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Dependencies

> uv sync --all-extras --refresh

### Architecture and design: Architecture

> CloudWatch Logs (aws/spans) │

### Technology and requirements: Prerequisites

> Python 3.13+ AWS CDK

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 38,213 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, constructs, moto, opentelemetry-exporter-otlp-proto-http, protobuf, pytest, requests
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambda/requirements.txt (capture: captured) — dependency clues: opentelemetry-exporter-otlp-proto-http, protobuf, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-11-06T20:11:11Z
- Last pushed: 2026-11-06T20:11:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-trace-exporter)
- [README](https://github.com/aws-samples/sample-agent-trace-exporter/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-trace-exporter/issues)
- [Releases](https://github.com/aws-samples/sample-agent-trace-exporter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
