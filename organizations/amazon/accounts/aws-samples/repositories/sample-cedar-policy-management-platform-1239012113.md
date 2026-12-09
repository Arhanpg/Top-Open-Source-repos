# aws-samples/sample-cedar-policy-management-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cedar-policy-management-platform](https://github.com/aws-samples/sample-cedar-policy-management-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cedar-policy-management-platform/blob/main/README.md)
- README blob SHA: a1cd59e72cfd0dc156684953c7154ba31c0a9879
- README bytes captured: 14270
- README truncated at capture limit: False
- Repository ID: 1239012113
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:27:13+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/paramanandmallik/cedar-policy-management-platform.git cd ┌─────────────────────────────────────────────────────────────────────┐ │ AUTHENTICATION PHASE Node.js 18+ pnpm 9+ The Lambda Authorizer validates

### README headings

- Cedar Policy Management Platform
- What This Does
- Architecture
- Prerequisites
- Quick Start
- 1. Clone and Install
- 2. Build All Packages
- 3. Bundle Lambda Functions
- 4. Bootstrap CDK (first time only)
- 5. Deploy
- 6. Post-Deploy Configuration
- Get outputs
- Update Cognito callback URLs with the CloudFront domain from outputs
- Edit CONFIG in deploy/demo/index.html with your outputs, then:
- 7. Create a Test User
- 8. Open the Demo
- Example Cedar Policies
- ALLOW: Permit All Authenticated Users
- DENY: Forbid All
- DENY: No Policies (Default Deny)
- ALLOW: Permit Only a Specific User
- DENY: Forbid Overrides Permit
- ALLOW: Action-Based (GET Only)
- ALLOW: Tenant-Scoped Isolation
- DENY: Condition Never Satisfied
- Key Cedar Concepts
- SDK: cedar-authorize
- Project Structure
- Built On Top Of
- Running Tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone and Install

> git clone https://github.com/paramanandmallik/cedar-policy-management-platform.git cd

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ AUTHENTICATION PHASE

### Technology and requirements: Prerequisites

> Node.js 18+ pnpm 9+

### Limitations and security: JWT Security

> The Lambda Authorizer validates

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 102,931 |
| HTML | 28,861 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, cedar-authorize, esbuild
- deploy/package.json (capture: captured) — dependency clues: @cedar-platform/cdk, aws-cdk, aws-cdk-lib, constructs, typescript
- deploy/express-api/package.json (capture: captured) — dependency clues: @codegenie/serverless-express, @types/express, cedar-authorize, express
- packages/cdk/package.json (capture: captured) — dependency clues: @cdklabs/cdk-verified-permissions, aws-cdk-lib, constructs, typescript, vitest
- packages/cicd/package.json (capture: captured) — dependency clues: @aws-sdk/client-verifiedpermissions, @cedar-platform/parser, @cedar-platform/shared-types, @cedar-platform/testing, fast-check, typescript, vitest
- packages/lambda-authorizer/package.json (capture: captured) — dependency clues: @aws-sdk/client-verifiedpermissions, @cedar-platform/shared-types, @types/jsonwebtoken, fast-check, jsonwebtoken, jwks-rsa, typescript, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-14T17:35:58Z
- Last pushed: 2026-07-23T23:37:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cedar-policy-management-platform)
- [README](https://github.com/aws-samples/sample-cedar-policy-management-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cedar-policy-management-platform/issues)
- [Releases](https://github.com/aws-samples/sample-cedar-policy-management-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
