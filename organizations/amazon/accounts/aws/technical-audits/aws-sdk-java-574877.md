# aws/aws-sdk-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:23:24+00:00

## Project purpose

The **AWS SDK for Java** enables Java developers to easily work with [Amazon Web Services][aws] and build scalable solutions with Amazon S3, Amazon DynamoDB, Amazon Glacier, and more.

## Why this project is used

The official AWS SDK for Java 1.x (In Maintenance Mode, End-of-Life on 12/31/2025). The AWS SDK for Java 2.x is available here: https://github.com/aws/aws-sdk-java-v2/

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, FreeMarker, Gherkin, Scilab, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-accessanalyzer, aws-java-sdk-account, aws-java-sdk-acm, aws-java-sdk-acmpca, aws-java-sdk-amplify, aws-java-sdk-amplifybackend, aws-java-sdk-core, aws-java-sdk-pom, aws-java-sdk-test-utils, japicmp-maven-plugin, jmespath-java, maven-compiler-plugin, maven-javadoc-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-java-sdk-appconfig/src/main/java/com/amazonaws/services/appconfig/model/Application.java, aws-java-sdk-appregistry/src/main/java/com/amazonaws/services/appregistry/model/Application.java, aws-java-sdk-appstream/src/main/java/com/amazonaws/services/appstream/model/Application.java, aws-java-sdk-connect/src/main/java/com/amazonaws/services/connect/model/Application.java

## Setup and usage

- Getting Started with AWS: Use [the AWS SDK for Java 2.x to get started][sdk-v2-getting-started].

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-java/blob/master/README.md
- README SHA: 0e7018dc6f87fc378132d399877071703c9b2f84
- Manifests: aws-java-sdk-accessanalyzer/pom.xml, aws-java-sdk-account/pom.xml, aws-java-sdk-acm/pom.xml, aws-java-sdk-acmpca/pom.xml, aws-java-sdk-amplify/pom.xml, aws-java-sdk-amplifybackend/pom.xml
- Sampled source files: aws-java-sdk-appconfig/src/main/java/com/amazonaws/services/appconfig/model/Application.java, aws-java-sdk-appregistry/src/main/java/com/amazonaws/services/appregistry/model/Application.java, aws-java-sdk-appstream/src/main/java/com/amazonaws/services/appstream/model/Application.java, aws-java-sdk-connect/src/main/java/com/amazonaws/services/connect/model/Application.java
- Git tree state: captured
- Evidence fingerprint: d202abd333c9abecc6f5a043a660baebf3e849933e5c768e2c8ae765027c0daa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
