# aws-samples/sample-aws-whats-new-analyzer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-whats-new-analyzer](https://github.com/aws-samples/sample-aws-whats-new-analyzer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-whats-new-analyzer/blob/main/README.md)
- README blob SHA: 127d2aa95f0973a327d0e228fade843e8b1bdb4d
- README bytes captured: 21201
- README truncated at capture limit: False
- Repository ID: 1236347461
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:18:24+00:00

### Short excerpt (up to 300 words)

> AWANA (AWS What's New ./scripts/token-usage-by-message.sh [REGION] [RUN_ID] Node.js 22+ AWS CDK This is sample code,

### README headings

- AWANA - account specific AWS what's new announcements
- What It Does
- Prerequisites
- How the Evaluation Works
- Ingestion
- Evaluation Pipeline
- Feedback Loop
- Deployment
- Testing Evaluation Variants
- Test data
- Running a test
- Running against real data (without seeding or wiping)
- Standalone reports
- Per message × evaluator, from the token usage records in DynamoDB
- Per Step Functions execution, from execution history (single variant)
- Promoting one variant to production
- Deletion
- Phase 1: disable CloudFront, remove Lambda@Edge, delete all stacks except edge-lambda
- Wait 30-60 minutes for Lambda@Edge replicas to drain and try again
- Phase 2: delete the edge-lambda stack
- Configuration
- Region Filtering
- Resilience
- Monitoring & Observability
- CloudWatch Alarms
- Token Usage
- Circuit Breaker
- Project Structure
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> AWANA (AWS What's New

### Getting started and usage: Per message × evaluator, from the token usage records in DynamoDB

> ./scripts/token-usage-by-message.sh [REGION] [RUN_ID]

### Technology and requirements: Prerequisites

> Node.js 22+ AWS CDK

### Limitations and security: Security

> This is sample code,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 154,983 |
| Python | 152,520 |
| Shell | 79,467 |
| JavaScript | 56,341 |
| CSS | 15,577 |
| HTML | 6,828 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, ts-node, typescript
- lib/layers/boto3/requirements.txt (capture: captured) — dependency clues: boto3
- src/crawlers/whats-new-crawler/requirements.txt (capture: captured) — dependency clues: defusedxml
- src/frontend/feedback-analyst/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-23T13:03:22Z
- Last pushed: 2026-07-28T17:45:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-whats-new-analyzer)
- [README](https://github.com/aws-samples/sample-aws-whats-new-analyzer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-whats-new-analyzer/issues)
- [Releases](https://github.com/aws-samples/sample-aws-whats-new-analyzer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
