# amazon-archives/aws-serverless-sqs-event-source

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-serverless-sqs-event-source
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:01:11+00:00

## Project purpose

This serverless app periodically polls a given SQS queue and invokes a given lambda function to process messages. The app handles all interactions with the SQS queue and gives a simple interface for your lambda function to indicate a message was processed successfully or if it should be retried (with a configurable retry delay).

## Why this project is used

A serverless app that polls an SQS queue and invokes a given lambda function to process the messages

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-cloudformation, aws-java-sdk-lambda, aws-java-sdk-sqs, aws-lambda-java-core, aws-lambda-java-events, aws-lambda-java-log4j2, aws-serverless-sqs-event-source-app, aws-serverless-sqs-event-source-java-messageprocessor, coveralls-maven-plugin, dagger, dagger-compiler, exec-maven-plugin, gson, guava, hamcrest-core, jacoco-maven-plugin, junit, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-compiler-plugin, maven-failsafe-plugin, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, mockito-core, slf4j-api
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/AppComponent.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/AppModule.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/Env.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/lambda/SQSPollerHandler.java

## Setup and usage

- Installation Steps: 1. Create an AWS account if you do not already have one and login
- Installation Steps: 1. Go to the app's page on the Serverless Application Repository and click "Deploy"
- Installation Steps: 1. Provide the required app parameters and deploy the app to your account.
- Installation Steps: Note - the S3 bucket used for uploads during the cloudformation stack deploy, must be in us-east-1 availability zone.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-serverless-sqs-event-source/blob/master/README.md
- README SHA: a2390dc2e97b7b50266babc609d25737c3421b13
- Manifests: aws-serverless-sqs-event-source-app/pom.xml, aws-serverless-sqs-event-source-java-messageprocessor/pom.xml
- Sampled source files: aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/AppComponent.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/AppModule.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/dagger/Env.java, aws-serverless-sqs-event-source-app/src/main/java/com/amazonaws/serverless/sqseventsource/lambda/SQSPollerHandler.java
- Git tree state: captured
- Evidence fingerprint: 2792109f008b94ca24361cb13a63caa7a5fec22980f652b7cbce930e17f68f5a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
