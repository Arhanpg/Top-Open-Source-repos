# aws-samples/amazon-athena-train-amazon-sagemaker

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-athena-train-amazon-sagemaker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:23:18+00:00

## Project purpose

This repo is created to demonstrate how to integrate Athena User Defined Function (UDF) with Amazon SageMaker

## Why this project is used

This repo is created to demonstrate how to integrate Athena User Defined Function (UDF) with Amazon SageMaker

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: arrow-memory, arrow-vector, athena-udfs, aws-athena-federation-sdk, aws-athena-query-federation, aws-java-sdk-athena, aws-java-sdk-glue, aws-java-sdk-kms, aws-java-sdk-lambda, aws-java-sdk-s3, aws-java-sdk-sagemaker, aws-java-sdk-secretsmanager, aws-lambda-java-core, aws-lambda-java-log4j2, bcprov-jdk15on, commons-logging, guava, jacoco-maven-plugin, jcl-over-slf4j, junit, license-maven-plugin, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-checkstyle-plugin, maven-javadoc-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, mockito-all, slf4j-api
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/CollectionsUtils.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/ArrowTypeComparator.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/Block.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/BlockAllocator.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-athena-train-amazon-sagemaker/blob/master/README.md
- README SHA: 9fc3d6a6ccdcbcf5096fbcdf043e56e6055f9a91
- Manifests: pom.xml, athena-federation-sdk/pom.xml, athena-udfs/pom.xml
- Sampled source files: athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/CollectionsUtils.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/ArrowTypeComparator.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/Block.java, athena-federation-sdk/src/main/java/com/amazonaws/athena/connector/lambda/data/BlockAllocator.java
- Git tree state: captured
- Evidence fingerprint: 5c6a6fe7c786a0afa73439b705ea3b9efd49fe860e739f9542a4c2805af27423

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
