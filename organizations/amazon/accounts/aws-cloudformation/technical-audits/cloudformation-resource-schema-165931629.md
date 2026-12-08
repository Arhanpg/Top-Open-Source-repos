# aws-cloudformation/cloudformation-resource-schema

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-resource-schema
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:57:27+00:00

## Project purpose

This document describes the Resource Provider Definition Schema which is a _meta-schema_ that extends draft-07 of JSON Schema to define a validating document against which resource schemas can be authored.

## Why this project is used

The CloudFormation Resource Schema defines the shape and semantic for resources provisioned by CloudFormation. It is used by provider developers using the CloudFormation RPDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-cloudformation-resource-schema, everit-json-schema, jacoco-maven-plugin, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-junit-jupiter, nexus-staging-maven-plugin, spotless-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/org/everit/json/schema/PublicJSONPointer.java, src/main/java/software/amazon/cloudformation/resource/BaseValidator.java, src/main/java/software/amazon/cloudformation/resource/exceptions/ValidationException.java, src/main/java/software/amazon/cloudformation/resource/Handler.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-resource-schema/blob/master/README.md
- README SHA: 80e56e65163cf5d315272b3b4b3c1f3751b0d843
- Manifests: pom.xml
- Sampled source files: src/main/java/org/everit/json/schema/PublicJSONPointer.java, src/main/java/software/amazon/cloudformation/resource/BaseValidator.java, src/main/java/software/amazon/cloudformation/resource/exceptions/ValidationException.java, src/main/java/software/amazon/cloudformation/resource/Handler.java
- Git tree state: captured
- Evidence fingerprint: e6c7e0e1fab5b0596cca36d7e99e131dffa922bba53b69e51b7e33077dde249e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
