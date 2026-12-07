# Azure/osdu-spi-partition

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-partition](https://github.com/Azure/osdu-spi-partition)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-partition/blob/main/README.md)
- README blob SHA: 945e8ebd53a5caa96e453304fe315f60752cf751
- README bytes captured: 6617
- README truncated at capture limit: False
- Repository ID: 1167996450
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI partition service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:08:11+00:00

### Short excerpt (up to 300 words)

> Partition keeps the registry of data partitions and each partition's properties, which other services look up at request time to find that partition's Azure resources.

### README headings

- OSDU Partition Service for Azure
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

### Introduction: OSDU Partition Service for Azure

> Partition keeps the registry of data partitions and each partition's properties, which other services look up at request time to find that partition's Azure resources.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 324,439 |
| Dockerfile | 11,746 |
| Shell | 10,046 |
| Go Template | 3,348 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: commons-lang3, flatten-maven-plugin, git-commit-id-maven-plugin, guava, httpclient, jackson-bom, jacoco-maven-plugin, json-smart, log4j-api, log4j-to-slf4j, logback-classic, logback-core, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, netty-bom
- build/Dockerfile (capture: captured)
- partition-acceptance-test/pom.xml (capture: captured) — dependency clues: commons-lang3, junit-bom, lombok, maven-compiler-plugin, maven-surefire-plugin, os-core-test, partition-acceptance-test
- partition-core/pom.xml (capture: captured) — dependency clues: assertj-core, jacoco-maven-plugin, json-smart, junit-jupiter, kotlin-stdlib, log4j-to-slf4j, logback-classic, lombok, maven-reporting-impl, maven-surefire-plugin, mockito-junit-jupiter, os-core-common, partition, partition-core, plexus-utils, spring-boot-starter-actuator, spring-boot-starter-security, spring-boot-starter-security-test, spring-boot-starter-test, spring-boot-starter-validation
- testing/pom.xml (capture: captured) — dependency clues: flatten-maven-plugin, lombok, maven-compiler-plugin, maven-enforcer-plugin, os-core-common, os-partition-testing
- provider/partition-azure/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-11-10T00:07:23Z
- Last pushed: 2026-12-01T02:12:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-partition)
- [README](https://github.com/Azure/osdu-spi-partition/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-partition/issues)
- [Releases](https://github.com/Azure/osdu-spi-partition/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
