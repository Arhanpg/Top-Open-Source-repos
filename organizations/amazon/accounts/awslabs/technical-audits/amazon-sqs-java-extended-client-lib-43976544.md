# awslabs/amazon-sqs-java-extended-client-lib

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sqs-java-extended-client-lib
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:20:09+00:00

## Project purpose

Amazon SQS Extended Client Library for Java =========================================== The **Amazon SQS Extended Client Library for Java** enables you to manage Amazon SQS message payloads with Amazon S3. This is especially useful for storing and retrieving messages with a message payload size greater than the current SQS limit of 256 KB, up to a maximum of 2 GB. Specifically, you can use this library to:

## Why this project is used

An extension to the Amazon SQS client that enables sending and receiving messages up to 2GB via Amazon S3.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-sqs-java-extended-client-lib, byte-buddy, central-publishing-maven-plugin, commons-logging, junit-jupiter, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, payloadoffloading-common, s3, sqs
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedAsyncClient.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedAsyncClientBase.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedClient.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedClientBase.java

## Setup and usage

- Getting Started: * **Sign up for AWS** -- Before you begin, you need an AWS account. For more information about creating an AWS account and retrieving your AWS credentials, see AWS Account and Credentials in the AWS SDK for Java Developer Guide.
- Getting Started: * **Sign up for Amazon SQS** -- Go to the Amazon SQS console to sign up for the service.
- Getting Started: * **Minimum requirements** -- To use the sample application, you'll need Java 7 (or later) and Maven 3. For more information about the requirements, see the Getting Started section of the Amazon SQS Developer Guide.
- Getting Started: * **Download** -- Download the latest preview release or pick it up from Maven:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sqs-java-extended-client-lib/blob/master/README.md
- README SHA: 9985c914dd1cb9c5bbd9b2ee283c3181fc69321c
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedAsyncClient.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedAsyncClientBase.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedClient.java, src/main/java/com/amazon/sqs/javamessaging/AmazonSQSExtendedClientBase.java
- Git tree state: captured
- Evidence fingerprint: 639d1e3da9b3cb1bacfe96d6ae233186bc4ac1d24000b3ce278b38e889aa03d9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
