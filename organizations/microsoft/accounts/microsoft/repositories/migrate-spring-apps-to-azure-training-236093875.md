# microsoft/migrate-spring-apps-to-azure-training

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/migrate-spring-apps-to-azure-training](https://github.com/microsoft/migrate-spring-apps-to-azure-training)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/migrate-spring-apps-to-azure-training/blob/master/README.md)
- README blob SHA: 8ff60728f78c5815f351f49a3c513ed9e4ae8558
- README bytes captured: 3663
- README truncated at capture limit: False
- Repository ID: 236093875
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Learn how to migrate existing Spring apps to Azure

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T02:00:53+00:00

### Short excerpt (up to 300 words)

> page_type: tutorial languages: java Prerequisites and environment setup.

### README headings

- Migrating Spring Applications to Azure Spring Cloud
- What you should expect
- Symbols
- Contents
- [00 - Prerequisites and Setup](00-setup-your-environment/README.md)
- [01 - Migrate a Spring Cloud Application](01-migrate-spring-cloud-application/README.md)
- [02 - Troubleshooting](02-troubleshooting/README.md)
- [03 - Observability and Scaling](03-observability-and-scaling/README.md)
- [04 - Enable Continuous Deployment](04-enable-continuous-deployment/README.md)
- [05 - Enable Blue-Green Deployment](05-enable-blue-green-deployment/README.md)
- [Conclusion](99-conclusion/README.md)
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> page_type: tutorial languages: java

### Technology and requirements: [00 - Prerequisites and Setup](00-setup-your-environment/README.md)

> Prerequisites and environment setup.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 133,754 |
| CSS | 88,825 |
| JavaScript | 63,426 |
| HTML | 33,611 |
| Shell | 6,083 |
| Dockerfile | 4,272 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- 00-setup-your-environment/Dockerfile (capture: captured)
- 01-migrate-spring-cloud-application/piggymetrics/pom.xml (capture: captured) — dependency clues: piggymetrics, spring-boot-starter-parent, spring-cloud-dependencies, spring-cloud-starter-azure-spring-cloud-client
- 01-migrate-spring-cloud-application/piggymetrics/account-service/Dockerfile (capture: captured)
- 01-migrate-spring-cloud-application/piggymetrics/account-service/pom.xml (capture: captured) — dependency clues: account-service, de.flapdoodle.embed.mongo, jacoco-maven-plugin, json-path, piggymetrics, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-mongodb, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-cloud-netflix-hystrix-stream, spring-cloud-starter-bus-amqp, spring-cloud-starter-config, spring-cloud-starter-netflix-eureka-client, spring-cloud-starter-netflix-hystrix, spring-cloud-starter-oauth2, spring-cloud-starter-openfeign, spring-cloud-starter-sleuth, spring-cloud-starter-zipkin
- 01-migrate-spring-cloud-application/piggymetrics/auth-service/Dockerfile (capture: captured)
- 01-migrate-spring-cloud-application/piggymetrics/auth-service/pom.xml (capture: captured) — dependency clues: auth-service, de.flapdoodle.embed.mongo, jacoco-maven-plugin, json-path, piggymetrics, spring-boot-maven-plugin, spring-boot-starter-data-mongodb, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-cloud-starter-config, spring-cloud-starter-netflix-eureka-client, spring-cloud-starter-oauth2, spring-cloud-starter-sleuth, spring-cloud-starter-zipkin

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 6
- Forks at capture: 3
- Last updated: 2026-10-30T23:45:19Z
- Last pushed: 2024-01-22T17:16:54Z
- Topics: application-insights, azure-monitor, azure-pipelines, azure-spring-cloud, distributed-tracing, github-actions, logging, spring, spring-boot, spring-cloud, spring-cloud-config, spring-cloud-service-registry

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/migrate-spring-apps-to-azure-training)
- [README](https://github.com/microsoft/migrate-spring-apps-to-azure-training/blob/master/README.md)
- [Issues](https://github.com/microsoft/migrate-spring-apps-to-azure-training/issues)
- [Releases](https://github.com/microsoft/migrate-spring-apps-to-azure-training/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
