# microsoft/Reversible-App-Sample

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Reversible-App-Sample](https://github.com/microsoft/Reversible-App-Sample)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Reversible-App-Sample/blob/main/README.md)
- README blob SHA: 56d4c261c053556a743066408f811e699e9154ce
- README bytes captured: 6230
- README truncated at capture limit: False
- Repository ID: 1038549774
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample application that demonstrates switching backend services using DAPR

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:40:40+00:00

### Short excerpt (up to 300 words)

> When running the Azure

### README headings

- Reversible App Sample – New README
- What the sample does
- Build once, switch freely
- Azure prerequisites (for Azure Service Bus mode)
- How to start the environments
- Option A: Local with RabbitMQ
- For RabbitMQ mode, you can keep only the Service Bus key empty; RabbitMQ connection is embedded in the component config.
- Option B: Cloud-like with Azure Service Bus
- Edit docker/dapr/secrets.json and set:
- {
- "servicebus-connection-string": "Endpoint=sb://<yournamespace>.servicebus.windows.net/;SharedAccessKeyName=<name>;SharedAccessKey=<key>"
- }
- Seeing the observer consume messages
- Azure Service Bus mode
- RabbitMQ mode
- Switching backends
- From Azure -> RabbitMQ
- From RabbitMQ -> Azure (ensure your Service Bus connection string is set)
- Notes and tips
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Azure prerequisites (for Azure Service Bus mode)

> When running the Azure

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 103,105 |
| PowerShell | 15,769 |
| JavaScript | 9,207 |
| CSS | 7,244 |
| Dockerfile | 2,916 |
| HTML | 552 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- java/native-api/Dockerfile (capture: captured)
- java/native-api/pom.xml (capture: captured) — dependency clues: azure-messaging-servicebus, customer-api, dotenv-java, jackson-databind, jackson-datatype-jsr310, native-maven-plugin, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-jdbc, opentelemetry-logback-appender-1.0, opentelemetry-sdk, opentelemetry-spring-boot-starter, postgresql, spring-aspects, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-validation, spring-boot-starter-web
- java/reversible-api/Dockerfile (capture: captured)
- java/reversible-api/pom.xml (capture: captured) — dependency clues: dapr-sdk, dapr-sdk-springboot, dotenv-java, jackson-databind, jackson-datatype-jsr310, native-maven-plugin, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-jdbc, opentelemetry-logback-appender-1.0, opentelemetry-sdk, opentelemetry-spring-boot-starter, postgresql, reversible-customer-api, spring-aspects, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-test
- java/reversible-observer/Dockerfile (capture: captured)
- java/reversible-observer/pom.xml (capture: captured) — dependency clues: cloudevents-core, cloudevents-json-jackson, customer-observer, dapr-sdk, dapr-sdk-springboot, jackson-databind, spring-boot-dependencies, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-actuator, spring-boot-starter-logging, spring-boot-starter-web

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 3
- Forks at capture: 5
- Last updated: 2026-07-15T12:51:50Z
- Last pushed: 2026-10-13T17:32:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Reversible-App-Sample)
- [README](https://github.com/microsoft/Reversible-App-Sample/blob/main/README.md)
- [Issues](https://github.com/microsoft/Reversible-App-Sample/issues)
- [Releases](https://github.com/microsoft/Reversible-App-Sample/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
