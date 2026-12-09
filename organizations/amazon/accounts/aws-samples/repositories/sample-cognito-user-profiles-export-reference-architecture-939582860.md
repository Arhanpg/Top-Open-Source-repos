# aws-samples/sample-cognito-user-profiles-export-reference-architecture

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cognito-user-profiles-export-reference-architecture](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture/blob/main/README.md)
- README blob SHA: 1a6656ae77fb6b65fc0704c9e01b275817b8eff7
- README bytes captured: 9858
- README truncated at capture limit: False
- Repository ID: 939582860
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Guidance for exporting user profiles, group details, and group memberships from an Amazon Cognito User Pool to an Amazon DynamoDB global table using AWS Step Functions and AWS Lambda.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:20:25+00:00

### Short excerpt (up to 300 words)

> Clone the sample-cognito-user-profiles-export-reference-architecture GitHub

### README headings

- Guidance for User Profiles Export with Amazon Cognito
- On This Page
- Architecture Overview
- Getting Started
- 1. Prerequsites
- 2. Clone the Cognito User Profiles Export Reference Architecture repository
- 3. Run unit tests
- 4. Declare environment variables
- 5. Create an Amazon S3 bucket
- 6. Build the Cognito User Profiles Export Reference Architecture for deployment
- 7. Upload deployment assets to your Amazon S3 bucket
- 8. Launch the Cognito User Profiles Export Reference Architecture
- File Structure
- Collection of operational metrics
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: 2. Clone the Cognito User Profiles Export Reference Architecture repository

> Clone the sample-cognito-user-profiles-export-reference-architecture GitHub

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 245,306 |
| Shell | 5,969 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/custom-resources/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudformation, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-sfn, @aws-sdk/client-ssm, aws-sdk-client-mock, axios, axios-mock-adapter, jest, uuid
- source/utils/package.json (capture: captured) — dependency clues: axios, axios-mock-adapter, jest, moment
- source/workflow-common/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-sfn, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/lib-dynamodb, aws-sdk-client-mock, jest
- source/workflow-export/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-sqs, @aws-sdk/lib-dynamodb, aws-sdk-client-mock, jest, uuid
- source/workflow-import/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-sqs, @aws-sdk/lib-dynamodb, @aws-sdk/node-http-handler, aws-sdk-client-mock, axios, axios-mock-adapter, jest, uuid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 7
- Forks at capture: 5
- Last updated: 2026-10-26T21:59:31Z
- Last pushed: 2026-02-11T13:04:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture)
- [README](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture/issues)
- [Releases](https://github.com/aws-samples/sample-cognito-user-profiles-export-reference-architecture/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
