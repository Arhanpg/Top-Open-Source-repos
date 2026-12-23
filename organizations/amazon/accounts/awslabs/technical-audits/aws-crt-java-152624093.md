# awslabs/aws-crt-java

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-crt-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:07:47+00:00

## Project purpose

Java Bindings for the AWS Common Runtime

## Why this project is used

Java bindings for the AWS Common Runtime

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, C, Shell, Python, CMake, Batchfile, Kotlin
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-crt, central-publishing-maven-plugin, commons-cli, customkeyops, exec-maven-plugin, graal-sdk, junit, junit-vintage-engine, maven-antrun-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, native-maven-plugin
- Build/package tools: Gradle build file, Gradle Kotlin build file, CMake configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: android/crt/src/main/java/software/amazon/awssdk/crt/android/CrtPlatformImpl.java, android/crt/src/main/java/software/amazon/awssdk/crt/io/TlsAndroidPrivateKeyOperationHandler.java, samples/CustomKeyOps/src/main/java/com/example/customkeyops/CustomKeyOps.java, samples/mqtt5/src/main/java/com/example/mqtt5/Mqtt5Sample.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform-Specific JARs: The aws-crt JAR in Maven Central is a large "uber" jar that contains compiled C libraries for many different platforms (Windows, Linux, etc). If size is an issue, you can pick a smaller platform-specific JAR by setting the .
- Platform-Specific JARs: Sample to use classifier from aws-crt:
- Platform-Specific JARs: software.amazon.awssdk.crt
- Platform-Specific JARs: software.amazon.awssdk.crt

## Evidence and provenance

- README: https://github.com/awslabs/aws-crt-java/blob/main/README.md
- README SHA: 3240cbb2dcdd56089e469dda0166e59183ff5820
- Manifests: build.gradle.kts, CMakeLists.txt, pom.xml, android/build.gradle, android/crt/build.gradle, samples/CustomKeyOps/pom.xml
- Sampled source files: android/crt/src/main/java/software/amazon/awssdk/crt/android/CrtPlatformImpl.java, android/crt/src/main/java/software/amazon/awssdk/crt/io/TlsAndroidPrivateKeyOperationHandler.java, samples/CustomKeyOps/src/main/java/com/example/customkeyops/CustomKeyOps.java, samples/mqtt5/src/main/java/com/example/mqtt5/Mqtt5Sample.java
- Git tree state: captured
- Evidence fingerprint: 106ae4c4dee4ebf644c0367783aac357d59d6d14360b595a472d8898f35e7115

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
