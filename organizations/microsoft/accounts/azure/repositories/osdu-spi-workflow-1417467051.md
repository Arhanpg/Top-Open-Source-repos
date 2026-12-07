# Azure/osdu-spi-workflow

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/osdu-spi-workflow](https://github.com/Azure/osdu-spi-workflow)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/osdu-spi-workflow/blob/main/README.md)
- README blob SHA: 0e3f147627533468fc25574ac481899d93dd000a
- README bytes captured: 8899
- README truncated at capture limit: False
- Repository ID: 1417467051
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

OSDU upstream fork for Azure SPI Workflow service

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:12:58+00:00

### Short excerpt (up to 300 words)

> Workflow registers ingestion workflows, starts each run as an Airflow DAG run, and tracks the run's status so callers can follow an ingestion from trigger

### README headings

- OSDU Workflow Service for Azure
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

### Introduction: OSDU Workflow Service for Azure

> Workflow registers ingestion workflows, starts each run as an Airflow DAG run, and tracks the run's status so callers can follow an ingestion from trigger

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 1,331,431 |
| Dockerfile | 11,258 |
| Shell | 10,046 |
| Python | 1,038 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: android-json, commons-collections4, commons-io, commons-lang3, flatten-maven-plugin, git-commit-id-maven-plugin, guava, jackson-bom, jacoco-maven-plugin, jersey-client, json, json-smart, jsoup, junit, lettuce-core, logback-classic, logback-core, lombok, mapstruct, mapstruct-processor
- build/Dockerfile (capture: captured)
- testing/pom.xml (capture: captured) — dependency clues: flatten-maven-plugin, log4j-api, log4j-to-slf4j, lombok, maven-compiler-plugin, maven-enforcer-plugin, maven-surefire-plugin, os-core-common, workflow-test
- workflow-acceptance-test/pom.xml (capture: captured) — dependency clues: junit-jupiter-engine, lombok, maven-compiler-plugin, maven-surefire-plugin, os-core-test, workflow-acceptance-test
- workflow-core/pom.xml (capture: captured) — dependency clues: jacoco-maven-plugin, jakarta.inject-api, jakarta.servlet-api, maven-compiler-plugin, netty-bom, os-workflow, spring-boot-starter-security, spring-boot-starter-security-test, spring-boot-starter-webmvc, spring-boot-starter-webmvc-test, spring-security-test, workflow-core
- provider/workflow-azure/pom.xml (capture: captured) — dependency clues: azure-storage-file-share, core-lib-azure, core-lib-azure-bom, jacoco-maven-plugin, json, lettuce-core, log4j-to-slf4j, logback-classic, netty-bom, os-workflow, spring-boot-maven-plugin, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-webmvc-test, spring-cloud-azure-starter-active-directory, spring-security-test, spring-security-web, workflow-azure, workflow-core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-06T20:09:14Z
- Last pushed: 2026-12-01T02:13:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/osdu-spi-workflow)
- [README](https://github.com/Azure/osdu-spi-workflow/blob/main/README.md)
- [Issues](https://github.com/Azure/osdu-spi-workflow/issues)
- [Releases](https://github.com/Azure/osdu-spi-workflow/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
