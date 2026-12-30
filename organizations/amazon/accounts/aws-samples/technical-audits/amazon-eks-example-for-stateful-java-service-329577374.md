# aws-samples/amazon-eks-example-for-stateful-java-service

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-example-for-stateful-java-service
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:47:39+00:00

## Project purpose

This repository aims to show how a stateful Java Service can be deployed on EKS. To still being able to scale the service Amazon ElastiCache is used to persist the state at a central place.

## Why this project is used

This repository aims to show how a stateful Java Service can be deployed on EKS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Java, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Spring-Boot-Session-Example, exec-maven-plugin, lettuce-core, spring-boot-configuration-processor, spring-boot-maven-plugin, spring-boot-starter-data-redis, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-thymeleaf, spring-boot-starter-web, spring-session-core, spring-session-data-redis
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/aws/ApplicationConfiguration.java, src/main/java/com/amazon/aws/Config.java, src/main/java/com/amazon/aws/controller/SessionController.java, src/main/java/com/amazon/aws/SpringBootSessionApplication.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-example-for-stateful-java-service/blob/main/README.md
- README SHA: 956cf456f01e431bbd7237961b3388190bf6ba18
- Manifests: Dockerfile, pom.xml
- Sampled source files: src/main/java/com/amazon/aws/ApplicationConfiguration.java, src/main/java/com/amazon/aws/Config.java, src/main/java/com/amazon/aws/controller/SessionController.java, src/main/java/com/amazon/aws/SpringBootSessionApplication.java
- Git tree state: captured
- Evidence fingerprint: c1fa1b84a252fe2de96ca10c377d9e1cf5d9508593c1d6c3559051d3ab5854db

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
