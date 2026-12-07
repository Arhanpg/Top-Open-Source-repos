# Azure/osdu-spi-indexer-queue

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-indexer-queue](https://github.com/Azure/osdu-spi-indexer-queue)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-indexer-queue/blob/main/README.md)
- README blob SHA: 182764c414a03f8e2847fa3f3b553a177ea50e8f
- README bytes captured: 8626
- README truncated at capture limit: False
- Repository ID: 1417474701
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI Indexer Queue service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:06:34+00:00

### Short excerpt (up to 300 words)

> Indexer Queue moves record and schema change events from Service Bus to the Indexer, so that what Storage and Schema write becomes searchable.

### README headings

- OSDU Indexer Queue Service for Azure
- At a glance
- Repository layout
- Build
- Configuration
- Test
- Deploy
- Service notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: OSDU Indexer Queue Service for Azure

> Indexer Queue moves record and schema change events from Service Bus to the Indexer, so that what Storage and Schema write becomes searchable.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 215,408 |
| Dockerfile | 11,258 |
| Shell | 10,046 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: commons-beanutils, commons-io, commons-lang3, gson, guava, guice-multibindings, hibernate-validator, indexer-queue, jackson-bom, jackson-databind, jackson-jaxrs-json-provider, jacoco-maven-plugin, jakarta.el-api, jakarta.json, jakarta.servlet-api, java-jwt, jersey-client, jetty-maven-plugin, joda-time, json-smart
- build/Dockerfile (capture: captured)
- indexer-queue-azure-enqueue/pom.xml (capture: captured) — dependency clues: EnqueueFunction, core-lib-azure, core-lib-azure-bom, gson, indexer-queue, jacoco-maven-plugin, junit-vintage-engine, lettuce-core, log4j-api, log4j-core, log4j-slf4j2-impl, log4j-to-slf4j, logback-classic, powermock-api-mockito2, powermock-module-junit4, spring-boot-configuration-processor, spring-boot-maven-plugin, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web
- indexer-queue-azure-requeue/pom.xml (capture: captured) — dependency clues: RequeueFunction, azure-functions-java-library, azure-functions-maven-plugin, azure-servicebus, guava, indexer-queue, jackson-annotations, jackson-bom, jackson-core, jacoco-maven-plugin, logback-classic, logback-core, maven-clean-plugin, maven-dependency-plugin, maven-resources-plugin, netty-bom, os-core-common, snakeyaml, spring-beans, spring-boot-dependencies
- testing/pom.xml (capture: captured) — dependency clues: os-indexer-queue-testing
- testing/indexer-queue-azure-enqueue/pom.xml (capture: captured) — dependency clues: azure-core-http-netty, core-lib-azure, gson, guava, httpcore, indexer-queue-azure-test, jackson-core, jackson-databind, jersey-client, junit, junit-jupiter-api, log4j-api, log4j-bom, lombok, maven-compiler-plugin, spring-boot-starter-logging

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-07T03:08:46Z
- Last pushed: 2026-12-02T00:37:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-indexer-queue)
- [README](https://github.com/Azure/osdu-spi-indexer-queue/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-indexer-queue/issues)
- [Releases](https://github.com/Azure/osdu-spi-indexer-queue/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
