# Azure/osdu-spi-indexer

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-indexer](https://github.com/Azure/osdu-spi-indexer)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-indexer/blob/main/README.md)
- README blob SHA: 556e1c02b4d1c11d482de063f7712fb5f2095337
- README bytes captured: 9170
- README truncated at capture limit: False
- Repository ID: 1417444193
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI Indexer service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:05:47+00:00

### Short excerpt (up to 300 words)

> Indexer keeps the search index in step with Storage: it turns each record change into an Elasticsearch document shaped by the record's schema, and rebuilds

### README headings

- OSDU Indexer Service for Azure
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

### Introduction: OSDU Indexer Service for Azure

> Indexer keeps the search index in step with Storage: it turns each record change into an Elasticsearch document shaped by the record's schema, and rebuilds

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,970,292 |
| Gherkin | 100,223 |
| ReScript | 68,512 |
| Dockerfile | 11,258 |
| Python | 10,899 |
| Shell | 10,154 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: commons-codec, elasticsearch-java, elasticsearch-rest-client, flatten-maven-plugin, git-commit-id-maven-plugin, guava, indexer-service, jackson-bom, jacoco-maven-plugin, json-smart, jts-io-common, lettuce-core, logback-classic, logback-core, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter
- build/Dockerfile (capture: captured)
- indexer-acceptance-test/pom.xml (capture: captured) — dependency clues: commons-lang3, indexer-acceptance-test, jackson-annotations, junit-bom, lombok, maven-compiler-plugin, maven-surefire-plugin, os-core-test
- indexer-core/pom.xml (capture: captured) — dependency clues: GeographicLib-Java, commons-beanutils, commons-codec, google-http-client, gson, guava, hibernate-validator, indexer-core, indexer-service, jackson-annotations, jackson-core, jackson-databind, jakarta.servlet-api, java-jwt, jjwt, jts-io-common, junit-vintage-engine, lettuce-core, lombok, maven-surefire-plugin
- testing/pom.xml (capture: captured) — dependency clues: cucumber-bom, flatten-maven-plugin, indexer-test, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-surefire-plugin, os-core-common, spring-boot-dependencies
- provider/indexer-azure/pom.xml (capture: captured) — dependency clues: azure-core, core-lib-azure, core-lib-azure-bom, indexer-azure, indexer-core, indexer-service, jacoco-maven-plugin, junit-vintage-engine, lettuce-core, log4j-to-slf4j, logback-classic, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-webmvc-test, spring-cloud-azure-starter-active-directory

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-06T20:04:27Z
- Last pushed: 2026-12-01T19:46:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-indexer)
- [README](https://github.com/Azure/osdu-spi-indexer/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-indexer/issues)
- [Releases](https://github.com/Azure/osdu-spi-indexer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
