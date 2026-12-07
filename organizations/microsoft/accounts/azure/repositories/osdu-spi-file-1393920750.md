# Azure/osdu-spi-file

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-file](https://github.com/Azure/osdu-spi-file)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-file/blob/main/README.md)
- README blob SHA: 45a2e7720cf68b754238e829c3238a234fee7b32
- README bytes captured: 7950
- README truncated at capture limit: False
- Repository ID: 1393920750
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI file service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:04:59+00:00

### Short excerpt (up to 300 words)

> File hands out time-bound signed URLs for uploading and downloading files, and stores the metadata record that describes each file once it lands.

### README headings

- OSDU File Service for Azure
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

### Introduction: OSDU File Service for Azure

> File hands out time-bound signed URLs for uploading and downloading files, and stores the metadata record that describes each file once it lands.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,043,354 |
| Gherkin | 36,040 |
| Dockerfile | 11,258 |
| Shell | 10,046 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: bcpkix-jdk18on, bcprov-jdk18on, bcutil-jdk18on, commons-collections4, commons-fileupload, commons-io, commons-lang3, flatten-maven-plugin, git-commit-id-maven-plugin, guava, hibernate-validator, jacoco-maven-plugin, jakarta.inject-api, json-smart, junit-jupiter, junit-vintage-engine, lettuce-core, log4j-api, log4j-to-slf4j, logback-classic
- build/Dockerfile (capture: captured)
- file-acceptance-test/pom.xml (capture: captured) — dependency clues: allure-bom, allure-cucumber7-jvm, allure-junit5, awaitility, cucumber-bom, cucumber-guice, cucumber-java, cucumber-java8, cucumber-junit, file-acceptance-test, guice, lombok, maven-compiler-plugin, maven-failsafe-plugin, os-core-test
- file-core/pom.xml (capture: captured) — dependency clues: file-core, gson, jackson-annotations, jackson-core, jackson-databind, jacoco-maven-plugin, jakarta.servlet-api, junit-jupiter, logback-classic, logback-core, lombok, maven-compiler-plugin, maven-surefire-plugin, org.apache.sling.javax.activation, os-file, rest-assured, snakeyaml, spring-beans, spring-boot-starter-security, spring-boot-starter-security-test
- testing/pom.xml (capture: captured) — dependency clues: awaitility, commons-lang3, cucumber-guice, cucumber-java, cucumber-java8, cucumber-junit, file-test-core, flatten-maven-plugin, guice, jjwt, junit, junit-jupiter, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-failsafe-plugin, maven-surefire-plugin, okhttp, os-core-common, os-file-test
- provider/file-azure/pom.xml (capture: captured) — dependency clues: azure-core, azure-sdk-bom, azure-storage-blob, byte-buddy, checker-compat-qual, core-lib-azure, file-azure, file-core, jacoco-maven-plugin, jakarta.servlet-api, junit, junit-jupiter, lettuce-core, log4j-slf4j-impl, log4j-to-slf4j, logback-classic, logback-core, lombok, lombok-mapstruct-binding, mapstruct

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T00:03:50Z
- Last pushed: 2026-12-01T02:12:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-file)
- [README](https://github.com/Azure/osdu-spi-file/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-file/issues)
- [Releases](https://github.com/Azure/osdu-spi-file/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
