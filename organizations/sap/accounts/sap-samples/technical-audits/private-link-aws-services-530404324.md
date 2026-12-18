# SAP-samples/private-link-aws-services

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/private-link-aws-services
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:23:14+00:00

## Project purpose

This repository contains sample applications for a selected list of AWS services, demonstrating how the AWS SDK must be configured so that the traffic goes over SAP Private Link service.

## Why this project is used

Sample apps to connect the SAP Private Link service to AWS services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: SQS, aws-java-sdk-core, bom, java-cfenv-boot, lambda, rds-data, rdsdata, s3, s3control, ses, sns, spring-boot-autoconfigure, spring-boot-maven-plugin, spring-boot-starter-mail, spring-boot-starter-parent, spring-boot-starter-validation, spring-boot-starter-web, spring-boot-starter-webflux, spring-boot-test-autoconfigure, spring-test, sqs
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/src/main/java/com/sap/pls/samples/lambda/Application.java, rds-data/src/main/java/com/sap/pls/samples/rds/Application.java, s3/src/main/java/com/sap/pls/samples/s3/Application.java, ses/src/main/java/com/sap/pls/samples/ses/Application.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/private-link-aws-services/blob/main/README.md
- README SHA: 3122dd3a07aa8ca31982c349b449515dc2a90175
- Manifests: lambda/pom.xml, rds-data/pom.xml, s3/pom.xml, ses/pom.xml, sns/pom.xml, sqs/pom.xml
- Sampled source files: lambda/src/main/java/com/sap/pls/samples/lambda/Application.java, rds-data/src/main/java/com/sap/pls/samples/rds/Application.java, s3/src/main/java/com/sap/pls/samples/s3/Application.java, ses/src/main/java/com/sap/pls/samples/ses/Application.java
- Git tree state: captured
- Evidence fingerprint: fec5035a8c7da299d99aae481303fd5d8d5ca2e70c21f122e7f7690fad3934ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
