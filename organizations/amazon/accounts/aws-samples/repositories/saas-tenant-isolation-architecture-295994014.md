# aws-samples/saas-tenant-isolation-architecture

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/saas-tenant-isolation-architecture](https://github.com/aws-samples/saas-tenant-isolation-architecture)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/saas-tenant-isolation-architecture/blob/master/README.md)
- README blob SHA: 40fc31ce3a41a1db9c3c86f1be2aa840d3a59cf7
- README bytes captured: 6637
- README truncated at capture limit: False
- Repository ID: 295994014
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T00:03:22+00:00

### Short excerpt (up to 300 words)

> This project contains source This repository contains a

### README headings

- Saas Tenant Isolation Architecture
- Overview
- ExportTenantData Function
- Template Pipeline
- Token Vending Layer
- Multi-Tenant DynamoDB Table
- AssumeRoleWatchDog
- Deploy the sample application
- Testing the Application
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project contains source

### Architecture and design: Saas Tenant Isolation Architecture

> This repository contains a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 31,030 |
| Makefile | 1,500 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pom.xml (capture: captured) — dependency clues: maven-compiler-plugin, maven-surefire-plugin, surefire-junit4, tenant-blog-project
- AssumeRoleWatchDog/pom.xml (capture: captured) — dependency clues: AssumeRoleWatchdog, aws-lambda-java-core, aws-lambda-java-events, gson, junit, lambda-logging, maven-shade-plugin, sdk-core, sns, tenant-blog-project
- ExportTenantData/pom.xml (capture: captured) — dependency clues: ExportTenantData, TokenVendingLayer, aws-lambda-java-core, aws-lambda-java-events, dynamodb-enhanced, jackson-core, jackson-databind, junit, lambda-logging, maven-shade-plugin, sdk-core, tenant-blog-project, url-connection-client
- TokenVendingLayer/pom.xml (capture: captured) — dependency clues: TokenVendingLayer, auth, jmustache, nimbus-jose-jwt, regions, s3, slf4j-api, sts, tenant-blog-project, url-connection-client, zip4j

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 9
- Last updated: 2026-01-22T02:12:22Z
- Last pushed: 2024-03-15T14:26:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/saas-tenant-isolation-architecture)
- [README](https://github.com/aws-samples/saas-tenant-isolation-architecture/blob/master/README.md)
- [Issues](https://github.com/aws-samples/saas-tenant-isolation-architecture/issues)
- [Releases](https://github.com/aws-samples/saas-tenant-isolation-architecture/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
