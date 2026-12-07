# Azure/osdu-spi-storage

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-storage](https://github.com/Azure/osdu-spi-storage)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-storage/blob/main/README.md)
- README blob SHA: d1916e8a1af07a00af2c21ceb5d8f4eda8cecacb
- README bytes captured: 8888
- README truncated at capture limit: False
- Repository ID: 1417406501
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI Storage service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:11:23+00:00

### Short excerpt (up to 300 words)

> Storage creates, versions, fetches, and deletes OSDU records, and publishes an event for every change so services such as the indexer can follow along.

### README headings

- OSDU Storage Service for Azure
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

### Introduction: OSDU Storage Service for Azure

> Storage creates, versions, fetches, and deletes OSDU records, and publishes an event for every change so services such as the indexer can follow along.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 2,925,514 |
| Dockerfile | 11,258 |
| Shell | 10,046 |
| HTML | 4,496 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: commons-codec, flatten-maven-plugin, git-commit-id-maven-plugin, guava, jackson-bom, json-smart, lettuce-core, logback-classic, logback-core, lombok, maven-compiler-plugin, maven-enforcer-plugin, netty-bom, os-core-common, os-storage, osdu-enforcer-rules, snakeyaml, spring-boot-dependencies, spring-boot-maven-plugin, spring-framework-bom
- build/Dockerfile (capture: captured)
- storage-acceptance-test/pom.xml (capture: captured) — dependency clues: allure-bom, lombok, maven-compiler-plugin, maven-surefire-plugin, os-core-test, storage-acceptance-test
- storage-core/pom.xml (capture: captured) — dependency clues: gson, jackson-databind, jackson-datatype-jdk8, jackson-datatype-jsr310, jackson-module-parameter-names, jacoco-maven-plugin, jakarta.annotation-api, jakarta.inject-api, jakarta.servlet-api, jakarta.validation-api, jakarta.xml.bind-api, jersey-common, json-patch, lettuce-core, lombok, maven-surefire-plugin, mockito-core, os-core-common, os-storage, spring-boot-maven-plugin
- testing/pom.xml (capture: captured) — dependency clues: flatten-maven-plugin, gson, log4j-api, log4j-to-slf4j, lombok, maven-compiler-plugin, maven-enforcer-plugin, os-core-common, os-storage-testing
- provider/storage-azure/pom.xml (capture: captured) — dependency clues: azure-storage-blob, core-lib-azure, core-lib-azure-bom, jacoco-maven-plugin, junit-vintage-engine, lettuce-core, log4j-to-slf4j, logback-classic, maven-surefire-plugin, os-storage, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-webmvc-test, spring-cloud-azure-starter-active-directory, spring-security-test, storage-azure, storage-core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T00:20:39Z
- Last pushed: 2026-12-04T00:42:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-storage)
- [README](https://github.com/Azure/osdu-spi-storage/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-storage/issues)
- [Releases](https://github.com/Azure/osdu-spi-storage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
