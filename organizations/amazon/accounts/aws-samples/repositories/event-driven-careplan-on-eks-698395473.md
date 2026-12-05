# aws-samples/event-driven-careplan-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/event-driven-careplan-on-eks](https://github.com/aws-samples/event-driven-careplan-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/event-driven-careplan-on-eks/blob/main/README.md)
- README blob SHA: 62adad09976ec230bb2b73b52ee87debec2122be
- README bytes captured: 4380
- README truncated at capture limit: False
- Repository ID: 698395473
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference architecture for building Event Driven Architectures (EDA) on Amazon EKS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:33:04+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Event Driven Care Plan on Amazon EKS
- Context
- Components
- Provider Schedule Service
- Care Plan Service
- Insurance Processor  Service
- Clinic Operations via EventBridge and AWS Lambda
- Application Flow
- Deployment options
- Option 1: Data on EKS version
- Option 2: Run locally
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 97,874 |
| HCL | 23,936 |
| Shell | 3,411 |
| Dockerfile | 2,867 |
| Python | 346 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- software/care-plan/Dockerfile (capture: captured)
- software/care-plan/pom.xml (capture: captured) — dependency clues: careplan, cloudevents-json-jackson, cloudevents-kafka, flyway-core, hamcrest-all, jackson-datatype-jsr310, postgresql, snappy-java, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-kafka, spring-kafka-test, spring-mock-mvc
- software/insurance-processor/Dockerfile (capture: captured)
- software/insurance-processor/pom.xml (capture: captured) — dependency clues: cloudevents-json-jackson, cloudevents-kafka, insuranceprocessor, jackson-datatype-jsr310, kafka-streams, snappy-java, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-oauth2-authorization-server, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-kafka
- software/provider-schedule/Dockerfile (capture: captured)
- software/provider-schedule/pom.xml (capture: captured) — dependency clues: cloudevents-json-jackson, cloudevents-kafka, flyway-core, hamcrest-all, postgresql, provider-schedule, snappy-java, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-parent, spring-boot-starter-security, spring-boot-starter-test, spring-boot-starter-web, spring-kafka, spring-kafka-test, spring-mock-mvc

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 1
- Last updated: 2026-02-04T22:52:59Z
- Last pushed: 2024-03-26T16:26:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/event-driven-careplan-on-eks)
- [README](https://github.com/aws-samples/event-driven-careplan-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/event-driven-careplan-on-eks/issues)
- [Releases](https://github.com/aws-samples/event-driven-careplan-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
