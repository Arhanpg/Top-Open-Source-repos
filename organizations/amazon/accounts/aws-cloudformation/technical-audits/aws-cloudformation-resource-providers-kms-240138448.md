# aws-cloudformation/aws-cloudformation-resource-providers-kms

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/aws-cloudformation-resource-providers-kms
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:03:58+00:00

## Project purpose

This repository contains AWS-owned resource providers for the AWS::KMS::* namespace.

## Why this project is used

AWS Key Management Service (KMS) makes it easy for you to create and manage cryptographic keys and control their use across a wide range of AWS services and in your applications. AWS KMS is a secure and resilient service that uses hardware security modules that have been validated under FIPS 140-2, or are in the process of being validated, to protect your keys. AWS KMS is integrated with AWS CloudTrail to provide you with logs of all key usage to help meet your regulatory and compliance needs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-cloudformation-rpdk-java-plugin, aws-kms-alias-handler, aws-kms-cloudformation, aws-kms-common, aws-kms-key-handler, aws-kms-replicakey-handler, build-helper-maven-plugin, exec-maven-plugin, jacoco-maven-plugin, junit-jupiter, kms, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-jar-plugin, maven-project-info-reports-plugin, maven-resources-plugin, maven-shade-plugin, maven-site-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, sdk-core, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: alias/src/main/java/software/amazon/kms/alias/AliasApiHelper.java, alias/src/main/java/software/amazon/kms/alias/BaseHandlerStd.java, alias/src/main/java/software/amazon/kms/alias/CallbackContext.java, alias/src/main/java/software/amazon/kms/alias/Configuration.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/aws-cloudformation-resource-providers-kms/blob/master/README.md
- README SHA: 9d0dde906c2eaf31f56a3b8e5f521fda1ab5958c
- Manifests: pom.xml, alias/pom.xml, common/pom.xml, key/pom.xml, replicakey/pom.xml
- Sampled source files: alias/src/main/java/software/amazon/kms/alias/AliasApiHelper.java, alias/src/main/java/software/amazon/kms/alias/BaseHandlerStd.java, alias/src/main/java/software/amazon/kms/alias/CallbackContext.java, alias/src/main/java/software/amazon/kms/alias/Configuration.java
- Git tree state: captured
- Evidence fingerprint: 1c7f9a7b93665bd73efb784d59c1646e52dc75dd5d7a45d294d9527a79322975

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
