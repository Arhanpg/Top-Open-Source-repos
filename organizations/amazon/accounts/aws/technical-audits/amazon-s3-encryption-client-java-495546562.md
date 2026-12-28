# aws/amazon-s3-encryption-client-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-s3-encryption-client-java
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T03:26:11+00:00

## Project purpose

This library provides an S3 client that supports client-side encryption. For more information and detailed instructions for how to use this library, refer to the Amazon S3 Encryption Client Developer Guide.

## Why this project is used

The Amazon S3 Encryption Client is a client-side encryption library that enables you to encrypt an object locally to ensure its security before passing it to Amazon Simple Storage Service (Amazon S3).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-s3-encryption-client-java, aws-crt, aws-java-sdk-bom, aws-java-sdk-kms, aws-java-sdk-s3, bcprov-jdk18on, bom, build-helper-maven-plugin, central-publishing-maven-plugin, commons-io, commons-logging, exec-maven-plugin, jacoco-maven-plugin, jcip-annotations, joda-time, junit-jupiter, junit-pioneer, kms, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-shade-plugin, maven-surefire-plugin, migration-v3-baseline, migration-v4-steps, mockito-core, s3, saaj-impl, spotbugs-annotations, sts
- Build/package tools: Gradle Kotlin build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/encryption/s3/algorithms/AlgorithmConstants.java, src/main/java/software/amazon/encryption/s3/algorithms/AlgorithmSuite.java, src/main/java/software/amazon/encryption/s3/CommitmentPolicy.java, src/main/java/software/amazon/encryption/s3/internal/ApiNameVersion.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-s3-encryption-client-java/blob/main/README.md
- README SHA: fe47e40198a6328adaed40375f9040d5e8a41021
- Manifests: Makefile, pom.xml, test-server/server/build.gradle.kts, migration_examples/v3-to-v4/v3/pom.xml, migration_examples/v3-to-v4/v4/pom.xml
- Sampled source files: src/main/java/software/amazon/encryption/s3/algorithms/AlgorithmConstants.java, src/main/java/software/amazon/encryption/s3/algorithms/AlgorithmSuite.java, src/main/java/software/amazon/encryption/s3/CommitmentPolicy.java, src/main/java/software/amazon/encryption/s3/internal/ApiNameVersion.java
- Git tree state: captured
- Evidence fingerprint: a4d2b39b86002643e3d93e507e7d2fec8344e9b1a62f30b41c9544145661a7cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
