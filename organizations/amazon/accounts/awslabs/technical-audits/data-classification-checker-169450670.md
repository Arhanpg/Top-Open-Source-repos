# awslabs/data-classification-checker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/data-classification-checker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:12:04+00:00

## Project purpose

A Java compiler plugin that checks that that data of a certain classification can only be passed to functions that are also classified as being able to handle that data.

## Why this project is used

Type system to detect accidental logging and inappropriate use of critical data in Java applications.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/checkerframework/checker/data_classification/ClassificationPolymorphism.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationChecker.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationVisitor.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/data-classification-checker/blob/master/README.md
- README SHA: 33ba58e60c7f63cfce00310e5da06aeb31e5d814
- Manifests: build.gradle
- Sampled source files: src/main/java/com/amazon/checkerframework/checker/data_classification/ClassificationPolymorphism.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationAnnotatedTypeFactory.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationChecker.java, src/main/java/com/amazon/checkerframework/checker/data_classification/DataClassificationVisitor.java
- Git tree state: captured
- Evidence fingerprint: 5feed494fe67266e7ebec1b5ed3c641b3c7c03d1ab236c471bf4af882b3cf014

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
