# google/conscrypt

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/conscrypt
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:13:20+00:00

## Project purpose

Hello Conscrypt Developers,

## Why this project is used

Conscrypt is a Java Security Provider that implements parts of the Java Cryptography Extension and Java Secure Socket Extension.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, C++, Python, Kotlin, Shell, Awk, CSS, C, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Gradle Kotlin build file, CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: android-stub/src/main/java/android/compat/annotation/ChangeId.java, android-stub/src/main/java/android/compat/Compatibility.java, android-stub/src/main/java/android/crypto/hpke/HpkeSpi.java, android-stub/src/main/java/android/pake/PakeClientKeyManagerParameters.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Using the Platform Version (Recommended):: To use the platform-provided Conscrypt, you generally don't need to do anything specific. When requesting an algorithm, omit the provider name. The Android system will automatically select the highest-priority provider that offers the requested algorithm, which is typically the built-in Conscrypt.
- Using the Platform Version (Recommended):: import javax.net.ssl.SSLContext;
- Using the Platform Version (Recommended):: import java.security.Security;
- Using the Platform Version (Recommended):: import java.security.Provider;
- Using the Platform Version (Recommended):: // Get an SSLContext instance using the default highest-priority provider
- Using the Platform Version (Recommended):: SSLContext sslContext = SSLContext.getInstance("TLS");
- Using the Platform Version (Recommended):: // Initialize and use sslContext
- Using the Platform Version (Recommended):: // Example: Listing providers to see what's available

## Evidence and provenance

- README: https://github.com/google/conscrypt/blob/master/README.md
- README SHA: b7c11577a508fcbd7b3b94fa2e5f8f9b578cc467
- Manifests: build.gradle, android-stub/build.gradle, android/build.gradle, android/CMakeLists.txt, api-doclet/build.gradle, build-logic/build.gradle.kts
- Sampled source files: android-stub/src/main/java/android/compat/annotation/ChangeId.java, android-stub/src/main/java/android/compat/Compatibility.java, android-stub/src/main/java/android/crypto/hpke/HpkeSpi.java, android-stub/src/main/java/android/pake/PakeClientKeyManagerParameters.java
- Git tree state: captured
- Evidence fingerprint: 2f266a4c230ae0a937af09c2896f09affc66c1c8ef75c0bc3ab0294785250737

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
