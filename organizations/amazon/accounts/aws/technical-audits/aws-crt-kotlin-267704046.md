# aws/aws-crt-kotlin

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-crt-kotlin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:08:32+00:00

## Project purpose

Kotlin bindings to the AWS Common Runtime

## Why this project is used

Kotlin bindings to the AWS Common Runtime

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Kotlin, CMake, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file, CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/AsyncShutdown.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/CachedCredentialsProvider.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/Credentials.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/CredentialsProvider.kt

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-crt-kotlin/blob/main/README.md
- README SHA: 4b04c8b27be3c07ea7652daca1ea49125269ac8c
- Manifests: build.gradle.kts, CMakeLists.txt, aws-crt-kotlin/build.gradle.kts, build-support/build.gradle.kts, docker-images/linux-arm64/Dockerfile, docker-images/linux-x64/Dockerfile
- Sampled source files: aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/AsyncShutdown.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/CachedCredentialsProvider.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/Credentials.kt, aws-crt-kotlin/common/src/aws/sdk/kotlin/crt/auth/credentials/CredentialsProvider.kt
- Git tree state: captured
- Evidence fingerprint: 337b0767f4640027df03f1ac427d459a4700574e44bf5d11fb288d1ac459281f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
