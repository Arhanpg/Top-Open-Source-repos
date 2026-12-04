# aws-cloudformation/aws-cloudformation-resource-providers-organizations

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/aws-cloudformation-resource-providers-organizations
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:47:45+00:00

## Project purpose

This repository contains AWS-owned resource providers for the AWS::Organizations::* namespace. The following are the resources supported:

## Why this project is used

The CloudFormation Resource Provider Package For AWS Organizations

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-cloudformation-rpdk-java-plugin, aws-organizations-account-handler, aws-organizations-organization-handler, aws-organizations-organizationalunit-handler, aws-organizations-policy-handler, aws-organizations-resourcepolicy-handler, bom, build-helper-maven-plugin, exec-maven-plugin, jacoco-maven-plugin, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-resources-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, organizations, spotbugs-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-organizations-account/src/main/java/software/amazon/organizations/account/AccountConstants.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/BaseHandlerStd.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/CallbackContext.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/ClientBuilder.java

## Setup and usage

- Usage: Instructions on repository setup and local development can be found in the Contributing Guidelines.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/aws-cloudformation-resource-providers-organizations/blob/main/README.md
- README SHA: f08f767c702bcb552bda16409d073af1df76c483
- Manifests: aws-organizations-account/pom.xml, aws-organizations-organization/pom.xml, aws-organizations-organizationalunit/pom.xml, aws-organizations-policy/pom.xml, aws-organizations-resourcepolicy/pom.xml
- Sampled source files: aws-organizations-account/src/main/java/software/amazon/organizations/account/AccountConstants.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/BaseHandlerStd.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/CallbackContext.java, aws-organizations-account/src/main/java/software/amazon/organizations/account/ClientBuilder.java
- Git tree state: captured
- Evidence fingerprint: a60e33d979fbc58de586cc1d4707929a6bbf4c73b25160d42d4a5c8d39f1e483

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
