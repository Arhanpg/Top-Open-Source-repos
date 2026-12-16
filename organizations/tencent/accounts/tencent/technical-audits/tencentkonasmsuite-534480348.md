# Tencent/TencentKonaSMSuite

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TencentKonaSMSuite
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T08:13:23+00:00

## Project purpose

English | **[中文]**

## Why this project is used

Tencent Kona SM Suite contains a set of Java security providers, which support algorithms SM2, SM3 and SM4, and protocols TLCP/GMSSL, TLS 1.3 (with RFC 8998) and TLS 1.2.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, C, Shell, C++, Kotlin, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: buildSrc/src/main/kotlin/CommonTest.kt, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/ECKeyPairGenPerfTest.java, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/KonaECDHKeyAgreementPerfTest.java, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/KonaECDSASignaturePerfTest.java

## Setup and usage

- Installation: All the artifacts (jar files) in Tencent Kona SM Suite are already uploaded to the [Maven Central] repository. Generally, it just needs to declare the artifacts as dependencies in the project build scripts. For example, a [Gradle] script can declare the dependencies as the below,
- Installation: implementation("com.tencent.kona:kona-crypto: ")
- Installation: implementation("com.tencent.kona:kona-pkix: ")
- Installation: implementation("com.tencent.kona:kona-ssl: ")
- Installation: implementation("com.tencent.kona:kona-provider: ")
- Installation: Note that, it is unnecessary to put all the providers into the classpath. Please declare the dependencies as you need. For example, if only need the ShangMi crypto algorithms and want to use provider Kona, the dependency declaration may look like the followings,
- Installation: implementation("com.tencent.kona:kona-crypto: ")
- Installation: implementation("com.tencent.kona:kona-provider: ")

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/TencentKonaSMSuite/blob/master/README.md
- README SHA: f4320843a4ddb767e1486cca30bebf2830ed674f
- Manifests: build.gradle.kts, buildSrc/build.gradle.kts, kona-crypto/build.gradle.kts, kona-demo/build.gradle.kts, kona-pkix/build.gradle.kts, kona-provider/build.gradle.kts
- Sampled source files: buildSrc/src/main/kotlin/CommonTest.kt, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/ECKeyPairGenPerfTest.java, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/KonaECDHKeyAgreementPerfTest.java, kona-crypto/src/jmh/java/com/tencent/kona/crypto/perf/KonaECDSASignaturePerfTest.java
- Git tree state: captured
- Evidence fingerprint: da41d9963516813cf10f76aece8015f6b2f751e30161d58557f0cbb2f03f855d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
