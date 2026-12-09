# aws-samples/sample-cross-system-limit-enforcement

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cross-system-limit-enforcement](https://github.com/aws-samples/sample-cross-system-limit-enforcement)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cross-system-limit-enforcement/blob/main/README.md)
- README blob SHA: dacda2b99366fcd5e6dd95e8cae68ac08d72b6e3
- README bytes captured: 21585
- README truncated at capture limit: False
- Repository ID: 1431187672
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:46:01+00:00

### Short excerpt (up to 300 words)

> The default (Aurora) profile **To run locally** **Java Already in place: The

### README headings

- Cross-System Limit Enforcement
- Architecture
- Request flow (numbered in the diagram)
- How the components work
- Prerequisites
- Project structure
- Run locally
- End-to-end demo with the in-process stub core
- seed a customer's legacy daily total
- choose the next core execution outcome: SUCCESS | FAILURE | TIMEOUT
- force the legacy total API down (drives fail-closed)
- manually trigger reconciliation (what the CronJob does in the cluster)
- Deploy to AWS
- Step 1 — Configure AWS credentials
- Recommended: temporary credentials via IAM Identity Center (AWS SSO)
- Verify the identity CDK will deploy as
- Step 2 — Bootstrap (one-time per account/region)
- Step 3 — Deploy
- Reuses an existing Cognito pool by default. Override via context if needed:
- -c cognitoUserPoolId=... -c cognitoClientId=... -c cognitoRegion=...
- Step 4 — Point kubectl at the cluster
- Step 5 — Create a user (if not reusing an existing account)
- Step 6 — Bind the user to a customer
- API
- Outcome → HTTP status
- The invariant and the reservation lifecycle
- Testing
- Unit tests
- Exercise the deployed system
- seed a customer's legacy daily total (near the limit)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How the components work

> The default (Aurora) profile

### Technology and requirements: Prerequisites

> **To run locally** **Java

### Limitations and security: Security

> Already in place: The

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 69,017 |
| TypeScript | 29,426 |
| JavaScript | 6,337 |
| Dockerfile | 1,560 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pom.xml (capture: captured) — dependency clues: cross-system-limit-enforcement, flyway-core, flyway-mysql, h2, mysql-connector-j, resilience4j-spring-boot3, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-data-redis, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-validation, spring-boot-starter-web
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v30, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- mock-legacy/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-28T04:09:22Z
- Last pushed: 2026-10-23T15:25:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cross-system-limit-enforcement)
- [README](https://github.com/aws-samples/sample-cross-system-limit-enforcement/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cross-system-limit-enforcement/issues)
- [Releases](https://github.com/aws-samples/sample-cross-system-limit-enforcement/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
