# aws-samples/sample-bedrock-managed-entitlements

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-managed-entitlements](https://github.com/aws-samples/sample-bedrock-managed-entitlements)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-managed-entitlements/blob/main/README.md)
- README blob SHA: fe36d90a8f27cb8ca4d9b2a7209f324341327c61
- README bytes captured: 24694
- README truncated at capture limit: False
- Repository ID: 1319334406
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample implementation that automates the distribution of managed entitlements for Amazon Bedrock across your AWS Organization. Deploy this in your management account to automatically create and activate License Manager grants whenever a new Marketplace private offer is accepted.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:47:12+00:00

### Short excerpt (up to 300 words)

> sequenceDiagram participant MP as This stack must be **This only applies to

### README headings

- Automate model subscriptions with managed entitlements for Amazon Bedrock
- Challenge
- Solution
- Scope & Limitations
- Choose Your Path
- Getting Started
- Prerequisites
- Deploy
- Clone
- Verify or enable License Manager and Marketplace org prerequisites
- Review the output, then apply only after confirming the target account
- Configure (interactive - auto-discovers org ID and licenses)
- Or configure manually:
- cp config/sellers.example.json config/sellers.json && edit config/sellers.json
- Deploy
- Seed DynamoDB with your allowed sellers
- Configuration
- Notifications
- From existing licenses
- From existing agreements
- Your Organization ID
- How It Works
- Architecture
- Grant Targeting
- Grant Activation
- Backfill Existing Licenses
- Legacy Offer Cleanup
- Auto-Accept Offers (Optional)
- Verifying & Testing
- Verifying Discounts

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> sequenceDiagram participant MP as

### Technology and requirements: Prerequisites

> This stack must be

### Limitations and security: Scope & Limitations

> **This only applies to

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 266,242 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambda/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-10-24T09:48:29Z
- Last pushed: 2026-10-27T07:31:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-managed-entitlements)
- [README](https://github.com/aws-samples/sample-bedrock-managed-entitlements/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-managed-entitlements/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-managed-entitlements/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
