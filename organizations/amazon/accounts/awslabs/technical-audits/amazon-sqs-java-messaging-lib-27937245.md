# awslabs/amazon-sqs-java-messaging-lib

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sqs-java-messaging-lib
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:22:57+00:00

## Project purpose

Amazon SQS Java Messaging Library ======================================== The **Amazon SQS Java Messaging Library** holds the Java Message Service compatible classes, that are used for communicating with Amazon Simple Queue Service. This project builds on top of the AWS SDK for Java to use Amazon SQS as the JMS (as defined in Jakarta 3.1 specification) provider for the messaging applications without running any additional software.

## Why this project is used

This Amazon SQS Java Messaging Library holds the Java Message Service compatible classes, that are used for communicating with Amazon Simple Queue Service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-sqs-java-messaging-lib, assertj-core, auth, central-publishing-maven-plugin, hamcrest, jakarta.jms-api, junit-jupiter, maven-compiler-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, slf4j-api, sqs, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/sqs/javamessaging/acknowledge/AcknowledgeMode.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/Acknowledger.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/AutoAcknowledger.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/BulkSQSOperation.java

## Setup and usage

- Getting Started: * **Sign up for AWS** — Before you begin, you need an AWS account. For more information about creating an AWS account and retrieving your AWS credentials, see AWS Account and Credentials in the AWS SDK for Java Developer Guide.
- Getting Started: * **Minimum requirements** — To use the sample application, you'll need Java 8 (or later) and Maven 3. For more information about the requirements, see the Getting Started section of the Amazon SQS Developer Guide.
- Getting Started: * **Download** — Download the latest release or pick it up from Maven:
- Getting Started: amazon-sqs-java-messaging-lib
- Getting Started: * **Further information** - Read the API documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sqs-java-messaging-lib/blob/master/README.md
- README SHA: 88b0d1d047719aae3a160ef387602803d886fcc6
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazon/sqs/javamessaging/acknowledge/AcknowledgeMode.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/Acknowledger.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/AutoAcknowledger.java, src/main/java/com/amazon/sqs/javamessaging/acknowledge/BulkSQSOperation.java
- Git tree state: captured
- Evidence fingerprint: e39a2e67a7aeac76243e59588450bd9b8e203b4b5ed0703e3a16e2d26daf51c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
