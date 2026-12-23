# awslabs/aws-crypto-policy-compliance-checker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-crypto-policy-compliance-checker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:21:43+00:00

## Project purpose

A Java compiler plugin that checks that no weak cipher algorithms are used with the Java crypto API.

## Why this project is used

A CheckerFramework plugin to detect the use of weak algorithms with the Java crypto API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceChecker.java, src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceVisitor.java, src/main/java/com/amazon/checkerframework/cryptopolicy/qual/CryptoBlackListed.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-crypto-policy-compliance-checker/blob/master/README.md
- README SHA: d7d8c89a8e9bc91870bf1efb7c4da62f9cfb0a72
- Manifests: build.gradle
- Sampled source files: src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceChecker.java, src/main/java/com/amazon/checkerframework/cryptopolicy/CryptoPolicyComplianceVisitor.java, src/main/java/com/amazon/checkerframework/cryptopolicy/qual/CryptoBlackListed.java
- Git tree state: captured
- Evidence fingerprint: 3b38832e15bcba03beaff52471ae5d2c08f245d1ed25ee9b9c781fab83514bb6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
