# aws-samples/sample-cognito-oauth2-token-exchange

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cognito-oauth2-token-exchange](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange/blob/main/README.md)
- README blob SHA: a4b5150fce2d99ef3c44d59cd5d161b3cd828e11
- README bytes captured: 18984
- README truncated at capture limit: False
- Repository ID: 1296472995
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:18:48+00:00

### Short excerpt (up to 300 words)

> This solution implements OAuth ✅ **RFC 8693 Compliant**: 1. **Create JWT Verify ┌─────────────────────────────────────────────────────────────────┐ │ OAuth 2.0 AWS CLI configured with This sample implements the

### README headings

- OAuth 2.0 Token Exchange with Amazon Cognito
- Table of Contents
- Overview
- Key Concepts
- Use Cases
- Architecture
- Components
- Why SSM Parameter Store?
- Features
- Deployment Options
- Differences between the two options
- Option A: AWS CloudFormation (YAML)
- Option B: AWS CDK (TypeScript)
- Disabling Delegation Claims
- Getting Started
- Prerequisites
- Quick Start (CloudFormation)
- Create layer directory
- Install aws-jwt-verify
- Create and publish layer
- Quick Start (CDK)
- Visual Demo
- Print the stack values you'll need
- Open the demo in your default browser
- Testing
- 1. Set Test User Password
- 2. Get User Access Token
- 3. Get Service Client Credentials
- 4. Exchange Token
- 5. Verify Delegation Claims

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This solution implements OAuth

### Features and capabilities: Features

> ✅ **RFC 8693 Compliant**:

### Getting started and usage: Quick Start (CloudFormation)

> 1. **Create JWT Verify

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────┐ │ OAuth 2.0

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security considerations

> This sample implements the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 54,949 |
| Shell | 28,736 |
| JavaScript | 661 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudformation, @aws-sdk/client-cognito-identity-provider
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, typescript
- cdk/lambda-layers/jwt-verify/nodejs/package.json (capture: captured) — dependency clues: aws-jwt-verify

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 1
- Last updated: 2026-10-12T23:51:54Z
- Last pushed: 2026-08-14T11:59:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange)
- [README](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange/issues)
- [Releases](https://github.com/aws-samples/sample-cognito-oauth2-token-exchange/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
