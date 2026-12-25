# awslabs/aws-lambda-kinesis-prewarming

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lambda-kinesis-prewarming
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:22:20+00:00

## Project purpose

This project aims to give customers a simple ability to ensure that AWS Lambda functions are 'warm' and ready to process messages when they are received from Amazon Kinesis. When you create an AWS Lambda function with an Event Source which reads from Amazon Kinesis Streams, AWS Lambda will run up to 1 container per Shard in the Stream:

## Why this project is used

Provides canary based prewarming of lambda functions for Kinesis Event Sources.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-core, aws-java-sdk-kinesis, aws-lambda-java-core, junit, kinesis-prewarming, lombok, maven-compiler-plugin, maven-shade-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/kinesis/scaling/AdjacentShards.java, src/main/java/com/amazonaws/services/kinesis/scaling/PercentDoubleSerialiser.java, src/main/java/com/amazonaws/services/kinesis/scaling/ShardHashInfo.java, src/main/java/com/amazonaws/services/lambda/kinesis/prewarming/KinesisShardPrewarmer.java

## Setup and usage

- Getting Started: This functionality is provided via the Serverless Application Model, which enables you to deploy Lambda applications, with their associated event sources and permissions, via AWS CloudFormation.
- Getting Started: You can launch the SAM stack which sets up the utility using the following templates:
- Getting Started: | --------------------------|
- Getting Started: | in ap-northeast-2 |
- Getting Started: | in ap-northeast-1 |
- Getting Started: | in ap-southeast-1 |
- Getting Started: | in ap-southeast-2 |
- Getting Started: This will load the template into the CloudFormation Web Console. Click 'Next' to go the the detail configuration:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lambda-kinesis-prewarming/blob/master/README.md
- README SHA: 35c3c314fc9ecb2a7e5a9c7701915afe03f1c204
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/kinesis/scaling/AdjacentShards.java, src/main/java/com/amazonaws/services/kinesis/scaling/PercentDoubleSerialiser.java, src/main/java/com/amazonaws/services/kinesis/scaling/ShardHashInfo.java, src/main/java/com/amazonaws/services/lambda/kinesis/prewarming/KinesisShardPrewarmer.java
- Git tree state: captured
- Evidence fingerprint: 8ad00c3885e572dd9357cbca6b73d6d3f65bb49f9678965974bf58260d6af02d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
