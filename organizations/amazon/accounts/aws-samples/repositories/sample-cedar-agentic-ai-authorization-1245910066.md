# aws-samples/sample-cedar-agentic-ai-authorization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cedar-agentic-ai-authorization](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization/blob/main/README.md)
- README blob SHA: 8c10259f4c3fdd7280ab985ddd1c4cc0d13be4f5
- README bytes captured: 21240
- README truncated at capture limit: False
- Repository ID: 1245910066
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enforce least-privilege authorization in multi-agent AI delegation chains using Cedar on AWS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T20:56:27+00:00

### Short excerpt (up to 300 words)

> Enforces least-privilege authorization in *Figure 1: End-to-end authorization Python 3.12 or later **AWS KMS:** Customer-managed key

### README headings

- Enforce least-privilege authorization in multi-agent AI chains using Cedar
- Introduction
- Architecture
- Authentication (steps 1-3)
- Authorization pipeline (steps 4-10)
- Context integrity through delegation hops
- Three-layer Cedar policy model
- Layer 1 (agent-to-tool)
- Layer 2 (agent-to-agent delegation)
- Layer 3 (originating user authorization)
- Agent topology and attributes
- Test scenarios
- Scenario A: Layer 3 enforcement (DENY)
- Scenario B: Authorized admin request (PERMIT)
- Scenario C: Delegation depth limit (DENY)
- Prerequisites
- Setup
- Running tests
- Unit + property + integration + load tests
- Cedar policy tests (separate conftest)
- Property tests only (9 correctness properties, 100 iterations each)
- Load tests only
- Deployment
- Bundle Lambda dependencies (Linux x86_64 wheels)
- Deploy all stacks (replace values with your own)
- Or deploy individually in order
- Note the API Gateway endpoint from LambdaStack outputs
- E2E testing against deployed API
- Set the API endpoint from the LambdaStack output
- Run E2E tests against the live API

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Enforces least-privilege authorization in

### Architecture and design: Architecture

> *Figure 1: End-to-end authorization

### Technology and requirements: Prerequisites

> Python 3.12 or later

### Limitations and security: Security hardening

> **AWS KMS:** Customer-managed key

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 556,746 |
| Cedar | 6,886 |
| Shell | 815 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cedarpy, constructs, jsonschema, pydantic
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 0
- Last updated: 2026-11-30T13:23:29Z
- Last pushed: 2026-12-23T01:35:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization)
- [README](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization/issues)
- [Releases](https://github.com/aws-samples/sample-cedar-agentic-ai-authorization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
