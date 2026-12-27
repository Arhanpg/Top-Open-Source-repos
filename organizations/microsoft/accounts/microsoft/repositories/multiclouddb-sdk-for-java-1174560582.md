# microsoft/multiclouddb-sdk-for-java

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/multiclouddb-sdk-for-java](https://github.com/microsoft/multiclouddb-sdk-for-java)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/multiclouddb-sdk-for-java/blob/main/README.md)
- README blob SHA: 4f56fdef41dd362f982aefcb4b14b48e818ce15f
- README bytes captured: 35528
- README truncated at capture limit: False
- Repository ID: 1174560582
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A portable database SDK that lets you write CRUD and query logic once and run it against a selection of databases provided by multi-cloud dbs, and switch providers by changing a single properties file, with zero code changes.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T19:13:26+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/microsoft/multiclouddb-sdk-for-java-samples.git cd Each is discovered via Please see SECURITY.md for

### README headings

- Multicloud DB SDK for Java
- Table of Contents
- Why Multicloud DB?
- Quick Start
- 1. Build
- Requires JDK 17+
- 2. Add dependencies
- 3. Write portable code
- 4. Native query escape hatch
- 5. Switch providers
- Cosmos DB
- --- OR ---
- DynamoDB
- --- OR ---
- Google Cloud Spanner
- multiclouddb.connection.emulatorHost=localhost:9010   # Optional - for emulator
- Portable Query DSL
- Expression Syntax
- Translation Examples
- Pipeline
- Architecture
- Modules
- API Surface
- SPI (Provider Interface)
- Provider Discovery
- Design Decisions
- Why Key Is an Explicit Parameter
- Supported Providers
- Configuration
- Cosmos DB connection properties

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> git clone https://github.com/microsoft/multiclouddb-sdk-for-java-samples.git cd

### Technology and requirements: 2. Add dependencies

> Each is discovered via

### Limitations and security: Security

> Please see SECURITY.md for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,831,229 |
| PowerShell | 197,423 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: azure-core, azure-cosmos, azure-identity, azure-json, dynamodb, flatten-maven-plugin, google-cloud-spanner, jcl-over-slf4j, junit-jupiter, logback-classic, maven-compiler-plugin, maven-enforcer-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, moditect-maven-plugin
- multiclouddb-api/pom.xml (capture: captured) — dependency clues: jackson-databind, junit-jupiter, logback-classic, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, multiclouddb-api, multiclouddb-sdk-java-parent, slf4j-api
- multiclouddb-conformance/pom.xml (capture: captured) — dependency clues: azure-cosmos, azure-identity, dynamodb, exec-maven-plugin, google-cloud-spanner, gson, jackson-databind, jcl-over-slf4j, junit-jupiter, logback-classic, maven-compiler-plugin, maven-dependency-plugin, maven-enforcer-plugin, maven-surefire-plugin, mockito-core, multiclouddb-api, multiclouddb-conformance, multiclouddb-provider-cosmos, multiclouddb-provider-dynamo, multiclouddb-provider-spanner
- multiclouddb-e2e/pom.xml (capture: captured) — dependency clues: exec-maven-plugin, jcl-over-slf4j, junit-jupiter, logback-classic, mockito-core, multiclouddb-api, multiclouddb-e2e, multiclouddb-provider-cosmos, multiclouddb-provider-dynamo, multiclouddb-provider-spanner, multiclouddb-sdk-java-parent
- multiclouddb-provider-cosmos/pom.xml (capture: captured) — dependency clues: azure-cosmos, azure-identity, junit-jupiter, logback-classic, maven-compiler-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, moditect-maven-plugin, multiclouddb-api, multiclouddb-provider-cosmos, multiclouddb-sdk-java-parent
- multiclouddb-provider-dynamo/pom.xml (capture: captured) — dependency clues: dynamodb, junit-jupiter, logback-classic, maven-jar-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, moditect-maven-plugin, multiclouddb-api, multiclouddb-provider-dynamo, multiclouddb-sdk-java-parent, sso, ssooidc, sts

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 7
- Forks at capture: 10
- Last updated: 2026-10-27T18:05:04Z
- Last pushed: 2026-12-25T23:43:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/multiclouddb-sdk-for-java)
- [README](https://github.com/microsoft/multiclouddb-sdk-for-java/blob/main/README.md)
- [Issues](https://github.com/microsoft/multiclouddb-sdk-for-java/issues)
- [Releases](https://github.com/microsoft/multiclouddb-sdk-for-java/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
