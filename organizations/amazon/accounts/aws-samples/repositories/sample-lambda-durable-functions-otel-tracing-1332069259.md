# aws-samples/sample-lambda-durable-functions-otel-tracing

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-durable-functions-otel-tracing](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing/blob/main/README.md)
- README blob SHA: 8ed9c40d04023f75ef7313f18439e8abb42b3fb9
- README bytes captured: 15662
- README truncated at capture limit: False
- Repository ID: 1332069259
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:35:39+00:00

### Short excerpt (up to 300 words)

> The sample deploys a This is the most **Python >= 3.11** **AWS **This is sample code,

### README headings

- Tracing AWS Lambda Durable Functions with OpenTelemetry
- Why tracing for durable functions?
- Overview
- Project Structure
- Prerequisites
- Quick Start
- Build
- Deploy
- Test
- Find the callback_id logged by the handler
- Resume — note: this command does NOT take --function-name; the callback_id
- already contains the reference to the execution.
- Testing
- `test/run-evidence-test.sh`
- Expected result
- 1. Single unified trace across invocations
- 2. Span-per-operation           # both invocations, under one trace
- 3. Log correlation
- Configuration
- Template settings (`template.yaml`)
- Plugin options (not exercised by this sample)
- Implementation Details
- IAM Permissions Required
- Security Considerations
- The callback ID is a bearer capability
- src/index.py
- README "Test" section
- Hardening checklist
- Cost
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The sample deploys a

### Features and capabilities: The callback ID is a bearer capability

> This is the most

### Technology and requirements: Prerequisites

> **Python >= 3.11** **AWS

### Limitations and security: Security Considerations

> **This is sample code,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 12,292 |
| Python | 3,170 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/requirements.txt (capture: captured) — dependency clues: aws-durable-execution-sdk-python, aws-durable-execution-sdk-python-otel

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-09-09T21:12:30Z
- Last pushed: 2026-09-09T21:09:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing)
- [README](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-durable-functions-otel-tracing/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
