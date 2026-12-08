# aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions/blob/main/README.md)
- README blob SHA: c04c2b02ac566e6e1a1f394a885aab016da9a9d7
- README bytes captured: 23566
- README truncated at capture limit: False
- Repository ID: 1228799530
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:46:23+00:00

### Short excerpt (up to 300 words)

> npm install -g aws-cdk The following diagram illustrates An active AWS account See SECURITY.md for vulnerability

### README headings

- Architecting Durable Workflows
- Implementations at a glance
- Architecture diagrams
- Durable execution lifecycle (Implementation 1)
- Hybrid architecture (Implementation 2)
- Human-in-the-loop callback flow
- Prerequisites
- One-time setup
- 1. Clone and set up
- 2. Install the CDK CLI
- 3. Bootstrap CDK (first time per account/region)
- 4. Build Lambda packages
- 5. Synthesize (validate before deploying)
- Implementation 1 — Lambda durable functions
- How it works
- SDK primitives covered
- Calling convention
- Correct — @durable_step returns Callable[[StepContext], T] when called with business args
- Wrong — do not wrap in a lambda
- Error handling
- Invocation
- What gets deployed
- Source files
- Deploy
- Test
- Standard order ($49.99 with two line items) — completes end to end
- High-value order ($250) — triggers manager approval callback
- Idempotency test — invokes twice with the same order to demonstrate deduplication
- Resume a suspended execution (manager approval)
- Approve

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install the CDK CLI

> npm install -g aws-cdk

### Architecture and design: Hybrid architecture (Implementation 2)

> The following diagram illustrates

### Technology and requirements: Prerequisites

> An active AWS account

### Limitations and security: Security

> See SECURITY.md for vulnerability

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 64,325 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- lambda/durable/requirements.txt (capture: captured) — dependency clues: aws-durable-execution-sdk-python, boto3
- lambda/hybrid/requirements.txt (capture: captured) — dependency clues: aws-durable-execution-sdk-python, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-06T18:24:48Z
- Last pushed: 2026-05-04T12:19:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions)
- [README](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions/issues)
- [Releases](https://github.com/aws-samples/sample-architecting-durable-workflows-using-lambda-durable-functions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
