# amazon-archives/aws-dynamodb-stream-eventbridge-fanout

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-dynamodb-stream-eventbridge-fanout
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:59:20+00:00

## Project purpose

This repository contains a serverless app that forwards events from a DynamoDB stream to an Amazon EventBridge event bus.

## Why this project is used

This is a serverless application that forwards events from a DynamoDB stream to an Amazon EventBridge event bus.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-dynamodb-stream-eventbridge-fanout, aws-java-sdk-dynamodb, aws-lambda-java-core, aws-lambda-java-events, aws-lambda-java-log4j, bom, coveralls-maven-plugin, dagger, dagger-compiler, dynamodb, eventbridge, exec-maven-plugin, jackson-annotations, jackson-databind, jacoco-maven-plugin, junit, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-antrun-plugin, maven-failsafe-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, slf4j-api, slf4j-log4j12, sqs, url-connection-client
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/dynamodb/stream/fanout/dagger/FanoutComponent.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/dagger/FanoutModule.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/lambda/Env.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/lambda/FanoutHandler.java

## Setup and usage

- Installation Steps: This app is published as a serverless application in the AWS Serverless Application Repository. You can install it using the following steps:
- Installation Steps: 1. Create an AWS account if you do not already have one and login
- Installation Steps: 1. Go to this app's page on the Serverless Application Repository
- Installation Steps: 1. Provide the required parameters and click "Deploy"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-dynamodb-stream-eventbridge-fanout/blob/master/README.md
- README SHA: d7e6ffabde427dc3d031681683b9dabf029dd035
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/dynamodb/stream/fanout/dagger/FanoutComponent.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/dagger/FanoutModule.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/lambda/Env.java, src/main/java/com/amazonaws/dynamodb/stream/fanout/lambda/FanoutHandler.java
- Git tree state: captured
- Evidence fingerprint: 5e7df70b0e4bb3b755fafdfaace249d81b160072d6df2bb9517a0060e111c8a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
