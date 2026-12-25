# awslabs/aws-kms-compliance-checker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-kms-compliance-checker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:15:08+00:00

## Project purpose

A Java compiler plugin that proves, at compile-time, that Java code only requests 256-bit data keys from AWS KMS.

## Why this project is used

A Java compiler plugin that proves, at compile-time, that Java code only requests 256-bit data keys from AWS KMS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-kms, aws-kms-compliance-checker, aws-kms-example, checker, checker-qual, jdk8, maven-compiler-plugin, maven-dependency-plugin
- Build/package tools: Gradle build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceChecker.java, src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceVisitor.java

## Setup and usage

- Usage: The Maven coordinates for the latest version are
- Usage: software.amazon.checkerframework:aws-kms-compliance-checker:1.0.2
- Usage: The (https://github.com/awslabs/aws-kms-compliance-checker/tree/master/examples)[examples] directory
- Usage: has examples of how to use the checker with some popular Java build systems.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-kms-compliance-checker/blob/master/README.md
- README SHA: f4091f6c66763a98682b845c69e332524dc6c816
- Manifests: build.gradle, examples/build.gradle, examples/pom.xml
- Sampled source files: src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceChecker.java, src/main/java/com/amazon/checkerframework/compliance/kms/ComplianceVisitor.java
- Git tree state: captured
- Evidence fingerprint: a103a29151b79bdd124f4c6ca493d9e7c30e36c6e822631849f02a13e2e6f8f4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
