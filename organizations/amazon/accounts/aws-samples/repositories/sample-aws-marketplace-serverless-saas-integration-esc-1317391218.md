# aws-samples/sample-aws-marketplace-serverless-saas-integration-esc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-marketplace-serverless-saas-integration-esc](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc/blob/main/README.md)
- README blob SHA: ed6e16d2646d032c84525b96242a6531ecf15165
- README bytes captured: 16422
- README truncated at capture limit: False
- Repository ID: 1317391218
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:51:11+00:00

### Short excerpt (up to 300 words)

> For SaaS Subscriptions or The sample in this AWS CLI configured with See CONTRIBUTING for more

### README headings

- AWS Marketplace - Serverless integration for SaaS products (European Sovereign Cloud)
- Resources
- Project Structure & Solution Architecture
- Register new customers
- Implementation
- Grant and revoke access to your product
- Grant access to new subscribers
- Update entitlement levels (Contracts and Contracts with consumption only)
- Revoke access to customers with expired contracts or cancelled subscriptions
- Metering for usage
- Implementation
- ESC-specific changes
- Deploying the application
- Prerequisites
- Build and deploy
- Parameters
- Post deployment steps
- Diagram of created resources
- Cleanup
- Set your stack name and profile
- If you deployed a registration page, empty the S3 bucket first.
- Resolve the real bucket name from the stack (do NOT use the parameter name).
- Empty the bucket completely: objects, versions, AND delete markers in one pass.
- `[Versions, DeleteMarkers][][]` covers both categories, and `(Objects || `[]`)`
- prevents the "value: None" ParamValidation error when the bucket has no
- versions or no delete markers (delete markers alone will block a stack delete).
- Delete the stack and wait for teardown to finish
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Metering for usage

> For SaaS Subscriptions or

### Architecture and design: Project Structure & Solution Architecture

> The sample in this

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 27,805 |
| Python | 3,998 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-marketplace-entitlement-service, @aws-sdk/client-marketplace-metering, @aws-sdk/client-s3, @aws-sdk/client-ses, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/util-dynamodb, winston

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-10-05T17:25:36Z
- Last pushed: 2026-09-17T12:49:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc)
- [README](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc/issues)
- [Releases](https://github.com/aws-samples/sample-aws-marketplace-serverless-saas-integration-esc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
