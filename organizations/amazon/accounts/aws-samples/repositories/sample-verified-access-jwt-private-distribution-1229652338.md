# aws-samples/sample-verified-access-jwt-private-distribution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-verified-access-jwt-private-distribution](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution/blob/main/README.md)
- README blob SHA: f2f5f7cbe7c2518b1d8e66c693526eece57eb415
- README bytes captured: 11683
- README truncated at capture limit: False
- Repository ID: 1229652338
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:18:51+00:00

### Short excerpt (up to 300 words)

> This system is a uv sync flowchart LR subgraph consumer["Consumer AWS CDK v2 installed

### README headings

- AVA JWT Key Private Distribution
- What This Is
- Architecture
- Scope
- Threat Model Summary
- Deployment
- CDK Deployment
- Prerequisites
- 1. Install dependencies
- 2. Bootstrap CDK in both accounts
- Producer account
- Consumer account
- 3. Deploy the FetcherStack in the producer account
- 4. Deploy the ConsumerStack in the consumer account
- Consumer Integration Snippet
- Process-local LRU cache: kid -> PEM string.
- Bounded to _MAX_CACHE_SIZE entries so that long-running processes do not
- accumulate stale keys indefinitely after AVA rotates its signing key.
- Override via the AVA_PEM_CACHE_SIZE environment variable if needed.
- Key rotation behavior
- Error Codes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Threat Model Summary

> This system is a

### Getting started and usage: 1. Install dependencies

> uv sync

### Architecture and design: Architecture

> flowchart LR subgraph consumer["Consumer

### Technology and requirements: Prerequisites

> AWS CDK v2 installed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 186,728 |
| HCL | 10,375 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-05-12T10:07:04Z
- Last pushed: 2026-08-05T02:47:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution)
- [README](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution/issues)
- [Releases](https://github.com/aws-samples/sample-verified-access-jwt-private-distribution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
