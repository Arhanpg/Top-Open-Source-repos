# awslabs/amazon-sns-java-extended-client-lib

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sns-java-extended-client-lib
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:14:37+00:00

## Project purpose

The **Amazon SNS Extended Client Library for Java** enables you to publish messages that are greater than the current SNS limit of 256 KB, up to a maximum of 2 GB. It saves the actual payload in S3 and publishes the reference of the stored S3 object to the topic. Subscribed SQS queues can use Amazon SQS Extended Client Library to dereference and retrieve the payload from S3. Other end-points, such as Lambda, can use Payload Offloading Java Common Library for AWS to dereference and retrieve the payload.

## Why this project is used

This AWS SNS client library allows to publish messages to SNS that exceed the 256 KB message size limit.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: JUnitParams, amazon-sqs-java-extended-client-lib, hamcrest-all, junit, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, mockito-core, nexus-staging-maven-plugin, payloadoffloading-common, s3, sns, sns-extended-client
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/software/amazon/sns/AmazonSNSExtendedAsyncClient.java, src/main/java/software/amazon/sns/AmazonSNSExtendedAsyncClientBase.java, src/main/java/software/amazon/sns/AmazonSNSExtendedClient.java, src/main/java/software/amazon/sns/AmazonSNSExtendedClientUtil.java

## Setup and usage

- Getting Started: * **Sign up for AWS** -- Before you begin, you need an AWS account. For more information about creating an AWS account, see create and activate aws account.
- Getting Started: * **Minimum requirements** Java 8 (or later) and Maven 3.
- Getting Started: * **Download** -- Download the latest preview release or pick it up from Maven:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sns-java-extended-client-lib/blob/main/README.md
- README SHA: 15105d463f6b0ce4599673a302352a722a56f5ff
- Manifests: pom.xml
- Sampled source files: src/main/java/software/amazon/sns/AmazonSNSExtendedAsyncClient.java, src/main/java/software/amazon/sns/AmazonSNSExtendedAsyncClientBase.java, src/main/java/software/amazon/sns/AmazonSNSExtendedClient.java, src/main/java/software/amazon/sns/AmazonSNSExtendedClientUtil.java
- Git tree state: captured
- Evidence fingerprint: 95ee69a7e6e9aed30f8faa0e5f68073d15d3fd66bab13f6c31ff335f964eef60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
