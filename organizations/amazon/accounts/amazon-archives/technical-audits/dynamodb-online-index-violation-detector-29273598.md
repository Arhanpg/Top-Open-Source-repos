# amazon-archives/dynamodb-online-index-violation-detector

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/dynamodb-online-index-violation-detector
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:10:09+00:00

## Project purpose

For an overview of the DynamoDB Online Index Violation Detector Tool, please refer to the AWS DynamoDB Documentation.

## Why this project is used

A tool for Amazon DynamoDB to find violations on an online GSI's hash key and range key.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk, commons-cli, commons-csv, dynamodb-online-index-violation-detector, guava, jms, jmxri, jmxtools, junit, log4j, maven-assembly-plugin, maven-surefire-plugin, mockito-all
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/online/index/AttributeValueConverter.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/AWSConnection.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/Correction.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/CorrectionReader.java

## Setup and usage

- Getting Started: To download the code and to build and create a runnable jar, use the following commands:
- Getting Started: git clone https://github.com/awslabs/dynamodb-online-index-violation-detector.git
- Getting Started: cd dynamodb-online-index-violation-detector
- Getting Started: This will generate a jar named ViolationDetector.jar in the dynamodb-online-index-violation-detector directory.
- Usage: You can run the generated jar named ViolationDetector.jar to start detecting and correcting violations on any DynamoDB table.
- Usage: java -jar ViolationDetector.jar [options]

## Limitations and caveats

- Limitations: - The 'recordDetails' option with value set as 'true' does not work for binary attribute values that cannot be encoded using UTF-8 character set.

## Evidence and provenance

- README: https://github.com/amazon-archives/dynamodb-online-index-violation-detector/blob/master/README.md
- README SHA: ae5f832940ce4714315422d86c9a113c142d4aae
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/online/index/AttributeValueConverter.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/AWSConnection.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/Correction.java, src/main/java/com/amazonaws/services/dynamodbv2/online/index/CorrectionReader.java
- Git tree state: captured
- Evidence fingerprint: 776ae705e55aca8524267cef3bf068f2decb2bf9aee7d1fcd3cdead6a17013e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
