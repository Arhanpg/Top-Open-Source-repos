# aws-samples/sample-lambda-extensions-appconfig-feature-toggles

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-extensions-appconfig-feature-toggles](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles/blob/main/README.md)
- README blob SHA: 2a519705309fb28fda379b036976a786db16f718
- README bytes captured: 16713
- README truncated at capture limit: False
- Repository ID: 1302961050
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:36:51+00:00

### Short excerpt (up to 300 words)

> A complete, deployable reference flowchart LR Client([Client]) --> AWS SAM CLI AWS **Least-privilege IAM.** The function's

### README headings

- AWS Lambda + AppConfig Feature Toggles
- Contents
- The problem it solves
- What's in this project
- Architecture
- How It Works
- Prerequisites
- Project layout
- Deploy
- Build
- Deploy (first time - guided)
- Deploy (subsequent)
- Test Locally
- Start local API
- Note: The AppConfig Extension is NOT available locally.
- For local testing, use the unit tests or mock the extension.
- Run Tests
- Unit tests (mocked, no AWS needed)
- Functional tests (black-box, against the deployed stack)
- Requires AWS credentials with read access and the stack already deployed.
- Defaults: STACK_NAME=feature-toggle-demo-dev, AWS_REGION=us-east-1
- NOTE: set AWS_REGION explicitly. The tests shell out to the `aws` CLI, and
- that subprocess resolves its own region from your environment/profile — which
- may NOT be us-east-1. If it points elsewhere, describe-stacks fails to find
- the stack and every functional test errors. Pin it to be safe:
- Override stack/region if needed:
- Run everything
- Proving the core benefit: flip a flag with **no Lambda redeploy**
- Discover the endpoint and AppConfig IDs from the stack (no hard-coding).
- 1. Note the current code hash — it must NOT change during a flag flip.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: AWS Lambda + AppConfig Feature Toggles

> A complete, deployable reference

### Architecture and design: Architecture

> flowchart LR Client([Client]) -->

### Technology and requirements: Prerequisites

> AWS SAM CLI AWS

### Limitations and security: Security considerations

> **Least-privilege IAM.** The function's

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 16,687 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-08-17T10:09:16Z
- Last pushed: 2026-07-16T16:45:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles)
- [README](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-extensions-appconfig-feature-toggles/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
