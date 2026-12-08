# aws-samples/sample-AICustomerService-validation-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-AICustomerService-validation-platform](https://github.com/aws-samples/sample-AICustomerService-validation-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-AICustomerService-validation-platform/blob/main/README.md)
- README blob SHA: 60e4b7e07b6f87a9a978d89120f4210f64348b41
- README bytes captured: 17784
- README truncated at capture limit: False
- Repository ID: 1233063974
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:15:16+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ │ Node.js 18+ Python 3.11+

### README headings

- Bedrock Knowledge Base QA Validation System
- Architecture
- Tech Stack
- Prerequisites
- Project Structure
- Deployment
- Step 1: Get Knowledge Base ID
- Step 2: Configure
- Step 3: Deploy Infrastructure
- First time only: bootstrap CDK
- Deploy
- Step 4: Note the Outputs
- Step 5: Build and Deploy Frontend
- Create .env file with CDK output values
- Build
- Upload to S3 (replace BUCKET_NAME with WebsiteBucketName from output)
- Invalidate CloudFront cache (use DistributionId from CDK output)
- Step 6: Create Users
- Step 7: Access
- Multi-Instance Deployment
- Updating
- Backend update
- Frontend update
- Local Development
- Backend
- Frontend
- API Endpoints
- IAM Permissions
- Required Services
- Policy 1: Deployment Policy (`qa-validation-deploy`)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐ │

### Technology and requirements: Prerequisites

> Node.js 18+ Python 3.11+

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 159,641 |
| TypeScript | 69,646 |
| CSS | 15,632 |
| JavaScript | 2,905 |
| HTML | 1,744 |
| Shell | 644 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity-provider, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, fast-check, react, react-dom, react-scripts, typescript, web-vitals
- lambda/requirements.txt (capture: captured) — dependency clues: boto3, botocore, hypothesis, moto, pytest, pytest-cov, python-dateutil, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-05-08T14:58:01Z
- Last pushed: 2026-07-24T06:46:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-AICustomerService-validation-platform)
- [README](https://github.com/aws-samples/sample-AICustomerService-validation-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-AICustomerService-validation-platform/issues)
- [Releases](https://github.com/aws-samples/sample-AICustomerService-validation-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
