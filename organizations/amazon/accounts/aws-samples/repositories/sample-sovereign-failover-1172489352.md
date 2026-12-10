# aws-samples/sample-sovereign-failover

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sovereign-failover](https://github.com/aws-samples/sample-sovereign-failover)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sovereign-failover/blob/main/README.md)
- README blob SHA: 9dea67024764aa0c5d9122f9ea85134b1d08267a
- README bytes captured: 14608
- README truncated at capture limit: False
- Repository ID: 1172489352
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample implements the concepts of sovereign failover for the AWS Frankfurt Region and the AWS European Sovereign Cloud.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:54:00+00:00

### Short excerpt (up to 300 words)

> The architecture is a Node.js 20.x or later

### README headings

- AWS Sovereign Failover Demo
- Architecture
- Network Architecture
- Authentication Mechanism: X.509 Certificate Signing
- Prerequisites
- Understanding AWS Partitions
- AWS CLI Configuration
- ~/.aws/config
- ~/.aws/credentials
- Configuration
- Deployment
- Monitoring Synchronization
- eu-central Forwarder Lambda logs
- eusc-de Sync Lambda logs
- Optional: Setup VPN Connection
- Development
- Making Code Changes
- Build specific Lambda
- Redeploy (use deploy-all.sh to ensure proper configuration)
- Note: deploy-all.sh updates Lambda environment variables after deployment
- to ensure IAM Roles Anywhere ARNs and API Keys are correctly configured
- Making Infrastructure Changes
- Build CDK code
- Preview changes
- Deploy changes (always use deploy-all.sh)
- Useful Scripts
- Check VPN connection status
- Update Lambda environment variables after manual changes
- Re-issue certificates (if expired or compromised)
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The architecture is a

### Technology and requirements: Prerequisites

> Node.js 20.x or later

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 61,487 |
| Shell | 58,796 |
| JavaScript | 2,009 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, typescript
- lambda/page-handler/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @types/aws-lambda, @types/node, typescript
- lambda/sync-handler/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @types/aws-lambda, @types/node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 1
- Last updated: 2026-07-02T09:11:53Z
- Last pushed: 2026-08-03T21:05:03Z
- Topics: aws-cdk, disaster-recovery, failover, sovereign, sovereignty

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sovereign-failover)
- [README](https://github.com/aws-samples/sample-sovereign-failover/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sovereign-failover/issues)
- [Releases](https://github.com/aws-samples/sample-sovereign-failover/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
