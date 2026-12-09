# aws-samples/sample-cedar-policy-based-search-filter

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cedar-policy-based-search-filter](https://github.com/aws-samples/sample-cedar-policy-based-search-filter)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cedar-policy-based-search-filter/blob/main/README.md)
- README blob SHA: 4dc8c564ce1a8f56dba60e67fcd73799ae48561d
- README bytes captured: 8426
- README truncated at capture limit: False
- Repository ID: 1287972647
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:26:49+00:00

### Short excerpt (up to 300 words)

> cd frontend npm install React SPA → API Java 21 (JDK) Maven See CONTRIBUTING for more

### README headings

- Cedar policy based search filtering
- Architecture
- Prerequisites
- Project Structure
- Build
- 1. Build the Java modules (CDK + Lambda)
- 2. Install frontend dependencies
- 3. Install data seeding Lambda dependencies
- Deploy
- 1. Bootstrap CDK (first time only)
- 2. Synthesize the CloudFormation template
- 3. Deploy the stack
- 4. Note the CDK outputs
- 5. Configure the frontend
- 6. Set user passwords
- Run the Frontend
- Demo Users
- Run Tests
- Lambda unit tests (Java)
- Lambda property-based tests (jqwik)
- Frontend lint
- Frontend build verification
- Verify CDK Synthesis
- Teardown
- Key Design Decisions
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install frontend dependencies

> cd frontend npm install

### Architecture and design: Architecture

> React SPA → API

### Technology and requirements: Prerequisites

> Java 21 (JDK) Maven

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 190,457 |
| TypeScript | 17,376 |
| JavaScript | 15,371 |
| HTML | 358 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: avp-opensearch-hr-portal
- cdk/pom.xml (capture: captured) — dependency clues: avp-opensearch-hr-portal, aws-cdk-lib, cdk, cdknag, constructs, exec-maven-plugin, junit-jupiter-api, junit-jupiter-engine, maven-compiler-plugin
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @eslint/js, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-router, typescript, typescript-eslint, vite
- lambda/pom.xml (capture: captured) — dependency clues: apache-client, avp-opensearch-hr-portal, aws-lambda-java-core, aws-lambda-java-events, jackson-annotations, jackson-core, jackson-databind, jedis, jqwik, junit-jupiter-api, junit-jupiter-engine, lambda, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, opensearch, verifiedpermissions
- cdk/src/main/resources/data-seeding-lambda/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-sts, @aws-sdk/credential-provider-node, @smithy/node-http-handler, @smithy/protocol-http, @smithy/signature-v4

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-23T12:59:15Z
- Last pushed: 2026-12-04T13:19:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cedar-policy-based-search-filter)
- [README](https://github.com/aws-samples/sample-cedar-policy-based-search-filter/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cedar-policy-based-search-filter/issues)
- [Releases](https://github.com/aws-samples/sample-cedar-policy-based-search-filter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
