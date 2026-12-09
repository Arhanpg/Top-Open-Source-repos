# aws-samples/sample-identity-recertification-vigil

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-identity-recertification-vigil](https://github.com/aws-samples/sample-identity-recertification-vigil)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-identity-recertification-vigil/blob/main/README.md)
- README blob SHA: 118952372d6fa1a8892bf3e27dda09072168287d
- README bytes captured: 11418
- README truncated at capture limit: False
- Repository ID: 1239346646
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless AWS access recertification engine: discover resources by owner tag, collect keep/trim/revoke decisions, and actually enforce them with scoped changes, hash-chained evidence, and rollback.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:43:39+00:00

### Short excerpt (up to 300 words)

> 1. **Discover**: enumerate resources The engine is fully AWS CLI v2 AWS The REST API requires

### README headings

- VIGIL: Access Recertification Engine
- Contents
- What it does
- Repository layout
- Architecture
- Prerequisites
- Quick start
- Clone the repository
- Build and deploy (creates its own Cognito pool if you don't supply one)
- Deploy parameters
- The UI
- Configuration
- Testing
- Security
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> 1. **Discover**: enumerate resources

### Architecture and design: Architecture

> The engine is fully

### Technology and requirements: Prerequisites

> AWS CLI v2 AWS

### Limitations and security: Security

> The REST API requires

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 187,786 |
| CSS | 32,627 |
| Shell | 8,348 |
| Python | 1,979 |
| HTML | 759 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- engine/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudtrail, @aws-sdk/client-dynamodb, @aws-sdk/client-iam, @aws-sdk/client-resource-groups-tagging-api, @aws-sdk/client-s3, @aws-sdk/client-ses, @aws-sdk/client-sqs, @aws-sdk/client-sts, @aws-sdk/lib-dynamodb
- ui/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @vitejs/plugin-react, aws-amplify, react, react-dom, react-router-dom, recharts, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-07-24T16:07:53Z
- Last pushed: 2026-10-18T10:27:37Z
- Topics: access-governance, access-review, aws-sam, cloud-security, compliance, iam, lambda, least-privilege, recertification, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-identity-recertification-vigil)
- [README](https://github.com/aws-samples/sample-identity-recertification-vigil/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-identity-recertification-vigil/issues)
- [Releases](https://github.com/aws-samples/sample-identity-recertification-vigil/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
