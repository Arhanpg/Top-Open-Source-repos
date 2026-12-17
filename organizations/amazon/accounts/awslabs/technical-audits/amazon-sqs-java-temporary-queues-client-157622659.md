# awslabs/amazon-sqs-java-temporary-queues-client

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sqs-java-temporary-queues-client
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:25:46+00:00

## Project purpose

The Temporary Queue Client lets you create lightweight, temporary queues that are deleted automatically when they are no longer in use. You can use the Temporary Queue Client for use in common messaging patterns such as Request-Response.

## Why this project is used

An Amazon SQS client that supports creating lightweight, automatically-deleted temporary queues, for use in common messaging patterns such as Request/Response. See http://aws.amazon.com/sqs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-sqs-java-temporary-queues-client, awaitility, commons-logging, junit-jupiter, maven-compiler-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, nexus-staging-maven-plugin, sqs, sts, test-utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/sqs/AmazonSQSIdleQueueDeletingClient.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequester.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequesterClient.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequesterClientBuilder.java

## Setup and usage

- Getting Started: 1. Before you begin, register for an AWS account. For more information about creating an AWS account and retrieving your AWS credentials, see AWS Account and Credentials in the _AWS SDK for Java Developer Guide._
- Getting Started: 2. Sign in to the Amazon SQS console.
- Getting Started: 3. To use the Temporary Queue client, you'll need Java 8 (or later) and Maven 3.
- Getting Started: 4. Download the latest release or add a Maven dependency into your pom.xml file:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sqs-java-temporary-queues-client/blob/master/README.md
- README SHA: 4b25a2f52c100bccef1ec305f1713ec8a1df77fb
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/sqs/AmazonSQSIdleQueueDeletingClient.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequester.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequesterClient.java, src/main/java/com/amazonaws/services/sqs/AmazonSQSRequesterClientBuilder.java
- Git tree state: captured
- Evidence fingerprint: d5140489555a7e4fec35b83bf35c92ec71eed543a2db00cbade718c3d21d28bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
