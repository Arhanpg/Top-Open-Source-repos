# microsoft/ApplicationInsights-Docker

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-Docker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:49:09+00:00

## Project purpose

This repo is not currently maintained or supported by Microsoft. Check out our official documentation for the latest investments in container monitoring.

## Why this project is used

Application Insights for Dockerized Apps

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: docker-py, python-dateutil
- Build/package tools: Gradle build file, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/microsoft/applicationinsights/agent/DockerAgent.java, src/main/java/com/microsoft/applicationinsights/agent/DockerContainerContextAgent.java, src/main/java/com/microsoft/applicationinsights/AgentBootstrapper.java, src/main/java/com/microsoft/applicationinsights/common/ApplicationInsightsSender.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-Docker/blob/master/README.md
- README SHA: 14a5ba3d2e7c8a2ede2f7be8934be79dfbce4802
- Manifests: build.gradle, docker/Dockerfile, docker/requirements.txt
- Sampled source files: src/main/java/com/microsoft/applicationinsights/agent/DockerAgent.java, src/main/java/com/microsoft/applicationinsights/agent/DockerContainerContextAgent.java, src/main/java/com/microsoft/applicationinsights/AgentBootstrapper.java, src/main/java/com/microsoft/applicationinsights/common/ApplicationInsightsSender.java
- Git tree state: captured
- Evidence fingerprint: 8758fc2e603e747f6545823429b4e19ae102b5d840b25826ae37ee59de1cf4b8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
