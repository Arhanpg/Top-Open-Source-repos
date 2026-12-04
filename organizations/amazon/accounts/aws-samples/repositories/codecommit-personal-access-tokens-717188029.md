# aws-samples/codecommit-personal-access-tokens

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/codecommit-personal-access-tokens](https://github.com/aws-samples/codecommit-personal-access-tokens)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/codecommit-personal-access-tokens/blob/main/README.md)
- README blob SHA: c25f249e753e93a7b3191d203b94acb22c677ef6
- README bytes captured: 10868
- README truncated at capture limit: False
- Repository ID: 717188029
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:45:28+00:00

### Short excerpt (up to 300 words)

> 1. User performs git NodeJS installed (v14.15.0+) AWS

### README headings

- AWS CodeCommit Personal Access Tokens
- Architecture
- Infrastructure Deployment
- Prerequisites
- Instructions
- Modify PAT proxy code
- Build and deploy PAT proxy container image
- Prerequisites
- Instructions
- Deploy to EKS
- Prerequisites
- Instructions
- Run the command to create the context:
- Use the context:
- Using the proxy
- Prerequisites
- Instructions
- Updating PAT Proxy Image
- Instructions
- Path to Production
- Teardown
- API Reference
- CLI Reference
- GenerateToken command:
- ListTokensByRepoID command:
- DeleteToken command:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 1. User performs git

### Technology and requirements: Prerequisites

> NodeJS installed (v14.15.0+) AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 16,486 |
| Go | 12,739 |
| JavaScript | 3,579 |
| Dockerfile | 356 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-authorizers-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-cdk/aws-lambda-nodejs, @aws-cdk/lambda-layer-kubectl-v26, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, install, jest, npm, source-map-support, sync-request, ts-jest, ts-node
- cli/package.json (capture: captured) — dependency clues: aws-sigv4-fetch, commander, node-fetch
- src/Dockerfile (capture: captured)
- src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue, github.com/aws/aws-sdk-go-v2/feature/dynamodb/expression, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/kms
- cdk/app/managementLambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-kms, @types/uuid, uuid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2024-08-08T23:01:33Z
- Last pushed: 2024-06-07T22:22:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/codecommit-personal-access-tokens)
- [README](https://github.com/aws-samples/codecommit-personal-access-tokens/blob/main/README.md)
- [Issues](https://github.com/aws-samples/codecommit-personal-access-tokens/issues)
- [Releases](https://github.com/aws-samples/codecommit-personal-access-tokens/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
