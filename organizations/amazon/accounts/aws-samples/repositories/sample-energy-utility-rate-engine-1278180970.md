# aws-samples/sample-energy-utility-rate-engine

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-energy-utility-rate-engine](https://github.com/aws-samples/sample-energy-utility-rate-engine)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-energy-utility-rate-engine/blob/main/README.md)
- README blob SHA: c792e24385e3f11c33ddef1707b34b07f74440e0
- README bytes captured: 22266
- README truncated at capture limit: False
- Repository ID: 1278180970
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless utility rate engine on AWS: author bill calculations in a spreadsheet-like language (RDL) that transpiles to compiled Rust Lambda. React UI for rate authoring, plus batch processing for rate-case modeling across millions of bills.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:22:25+00:00

### Short excerpt (up to 300 words)

> 1. **RDL (Rate Definition After deploying with --seed-data, **Key components:** 7 DynamoDB Node.js 22+ AWS CLI See CONTRIBUTING for more

### README headings

- Energy Utility Rate Engine
- The Problem
- The Solution
- Key Features
- Use Cases
- How the Rate Language Works
- Screenshots
- Architecture
- Batch Processing & Rate-Case Modeling at Scale
- Prerequisites
- Deployment
- First Login
- Usage Walkthrough
- 1. Review the Seeded Scenario
- 2. Explore the Configuration
- 5. Deploy the Scenario
- 6. Test a Calculation
- 7. Modify and Redeploy
- 8. Batch Processing
- 9. Create a New Scenario (Rate Modeling)
- Testing
- Python: RDL parsing + Rust code generation (fast, ~90 unit tests)
- Python: end-to-end — generates the real Rust Lambda from seed RDL, compiles it,
- and asserts to the penny accurate bill totals (requires the Rust toolchain; slow, ~4 min)
- CDK stack + IAM least-privilege assertions
- API handler routing/validation
- Frontend unit tests + RDL validator
- Cleanup
- Performance
- Single-calculation latency

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> 1. **RDL (Rate Definition

### Getting started and usage: Usage Walkthrough

> After deploying with --seed-data,

### Architecture and design: Architecture

> **Key components:** 7 DynamoDB

### Technology and requirements: Prerequisites

> Node.js 22+ AWS CLI

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 397,980 |
| Python | 115,943 |
| Jinja | 21,516 |
| Rust | 9,183 |
| Shell | 7,494 |
| CSS | 4,650 |
| JavaScript | 1,616 |
| HTML | 414 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript, vitest
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-cognito-identity-provider, @eslint/js, @fontsource-variable/geist, @monaco-editor/react, @tailwindcss/vite, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, class-variance-authority, clsx, date-fns, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals
- cdk/lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-codebuild, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @types/aws-lambda, @types/node, aws-sdk-client-mock, typescript, vitest
- cdk/lambda/dsl-generator/requirements.txt (capture: captured) — dependency clues: boto3, jinja2, lark

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-09-07T10:52:18Z
- Last pushed: 2026-10-18T14:12:09Z
- Topics: aws, billing, billing-engine, dsl, energy, rate-engine, react, rust, serverless, step-functions, utilities

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-energy-utility-rate-engine)
- [README](https://github.com/aws-samples/sample-energy-utility-rate-engine/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-energy-utility-rate-engine/issues)
- [Releases](https://github.com/aws-samples/sample-energy-utility-rate-engine/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
