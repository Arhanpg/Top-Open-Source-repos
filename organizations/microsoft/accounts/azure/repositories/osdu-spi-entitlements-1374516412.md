# Azure/osdu-spi-entitlements

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-entitlements](https://github.com/Azure/osdu-spi-entitlements)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-entitlements/blob/main/README.md)
- README blob SHA: 1304b74e1eeea00dd2c1afe8ae09714cc260cd56
- README bytes captured: 7812
- README truncated at capture limit: False
- Repository ID: 1374516412
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI entitlements service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:04:11+00:00

### Short excerpt (up to 300 words)

> Entitlements manages the groups that govern access in OSDU: who belongs to which group, and which groups a caller holds when another service checks authorization.

### README headings

- OSDU Entitlements Service for Azure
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

### Introduction: OSDU Entitlements Service for Azure

> Entitlements manages the groups that govern access in OSDU: who belongs to which group, and which groups a caller holds when another service checks authorization.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,239,952 |
| Dockerfile | 11,258 |
| Shell | 10,046 |
| Python | 1,955 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: entitlements-v2-service, flatten-maven-plugin, git-commit-id-maven-plugin, guava, jackson-bom, jacoco-maven-plugin, json-smart, lettuce-core, log4j-api, log4j-core, log4j-jul, logback-classic, logback-core, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, netty-bom
- build/Dockerfile (capture: captured)
- entitlements-v2-acceptance-test/pom.xml (capture: captured) — dependency clues: allure-junit5, entitlements-v2-acceptance-test, httpclient5, junit-jupiter-engine, junit-platform-launcher, lombok, maven-compiler-plugin, maven-surefire-plugin, oauth2-oidc-sdk, os-core-common, os-core-test
- entitlements-v2-core/pom.xml (capture: captured) — dependency clues: dsl-json, entitlements-v2-core, entitlements-v2-service, jackson-annotations, jackson-databind, jacoco-maven-plugin, junit, junit-vintage-engine, lombok, maven-compiler-plugin, maven-surefire-plugin, mockito-core, os-core-common, spring-boot-starter-security, spring-boot-starter-security-test, spring-boot-starter-test, spring-boot-starter-validation, spring-boot-starter-webmvc, spring-boot-starter-webmvc-test, spring-webmvc
- testing/pom.xml (capture: captured) — dependency clues: flatten-maven-plugin, lombok, maven-compiler-plugin, maven-enforcer-plugin, os-core-common, os-entitlements-v2-testing
- provider/entitlements-v2-azure/pom.xml (capture: captured) — dependency clues: awaitility, awaitility-proxy, commons-beanutils, commons-configuration2, core-lib-azure, core-lib-azure-bom, embedded-redis, entitlements-v2-azure, entitlements-v2-core, entitlements-v2-service, gremlin-driver, gremlin-shaded, gremlin-shaded-fix, gremlin-util, jackson-annotations, jackson-core, jackson-databind, jacoco-maven-plugin, java-jwt, junit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-10T00:08:16Z
- Last pushed: 2026-12-04T00:16:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-entitlements)
- [README](https://github.com/Azure/osdu-spi-entitlements/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-entitlements/issues)
- [Releases](https://github.com/Azure/osdu-spi-entitlements/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
