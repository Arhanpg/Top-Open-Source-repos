# aws-samples/sample-serverless-multi-document-idp-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-multi-document-idp-on-aws](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws/blob/main/README.md)
- README blob SHA: d80a7fc7e21a098af931070705be0111b47d4f51
- README bytes captured: 11345
- README truncated at capture limit: False
- Repository ID: 1232376544
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A full-stack serverless application that automates document processing using AWS Bedrock Data Automation (BDA). Upload documents through an Angular web interface hosted on AWS Amplify, and get structured data extraction powered by a CDK-deployed backend.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:26:48+00:00

### Short excerpt (up to 300 words)

> git clone <repository-url> cd Node.js 22.x or later See CONTRIBUTING.md#security-issue-notifications for how

### README headings

- Serverless Multi-Document Intelligent Document Processing on AWS
- Table of Contents
- Architecture
- Supported Document Types
- Getting Started
- Prerequisites
- Supported Regions
- Deployment
- Step 1: Install Dependencies and Run Tests
- Step 2: Create the Bedrock Data Automation (BDA) Project
- Step 3: Deploy the Backend
- WAF stack always needs us-east-1
- Bootstrap the target region too (skipped if it's already us-east-1)
- Look up the BDA Project ARN by name
- Step 4: Deploy the Frontend to Amplify
- Step 5: Create a Cognito User
- Look up the User Pool ID from the backend stack outputs
- Set to your email address
- Step 6: Access the Application
- Cost Estimation
- Cleanup
- 1. Delete the CDK Stacks
- Destroy both stacks (respects dependency order)
- 2. Delete the BDA Project
- 3. Verify Cleanup
- Next Steps
- Deployment Considerations
- Data classification
- Security
- Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 1: Install Dependencies and Run Tests

> git clone <repository-url> cd

### Technology and requirements: Prerequisites

> Node.js 22.x or later

### Limitations and security: Security

> See CONTRIBUTING.md#security-issue-notifications for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 121,452 |
| CSS | 16,049 |
| HTML | 14,880 |
| Shell | 4,409 |
| JavaScript | 491 |
| SCSS | 258 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @angular/animations, @angular/build, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @aws-amplify/ui-angular, @types/jest, @types/uuid, aws-amplify, jest, rxjs, ts-jest
- infra/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-bedrock-data-automation-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @types/jest, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-09T14:50:39Z
- Last pushed: 2026-10-30T18:15:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws)
- [README](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-multi-document-idp-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
