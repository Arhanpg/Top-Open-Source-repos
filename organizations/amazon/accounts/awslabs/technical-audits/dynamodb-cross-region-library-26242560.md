# awslabs/dynamodb-cross-region-library

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dynamodb-cross-region-library
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:33:28+00:00

## Project purpose

**_[IMPORTANT]_ Dynamodb now provides server-side support for cross-region replication using Global Tables. Please use that instead of this client-side library. For more details about Global Tables, please see https://aws.amazon.com/dynamodb/global-tables/**

## Why this project is used

A library to facilitate cross-region replication with Amazon DynamoDB Streams.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-kinesis-connectors, aws-java-sdk-bom, aws-java-sdk-cloudwatch, aws-java-sdk-dynamodb, aws-java-sdk-logs, commons-lang3, download-maven-plugin, dynamodb-cross-region-replication, dynamodb-streams-kinesis-adapter, easymock, guava, jcommander, junit, log4j, lombok, maven-compiler-plugin, maven-dependency-plugin, maven-failsafe-plugin, maven-resources-plugin, maven-shade-plugin, maven-surefire-plugin, powermock-api-easymock, powermock-module-junit4, process-exec-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/CommandLineArgs.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/CommandLineInterface.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/DynamoDBBuffer.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/DynamoDBConnectorConstants.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/dynamodb-cross-region-library/blob/master/README.md
- README SHA: ab6705a117b42cf76182edecc2edf876a11d77f3
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/CommandLineArgs.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/CommandLineInterface.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/DynamoDBBuffer.java, src/main/java/com/amazonaws/services/dynamodbv2/streams/connectors/DynamoDBConnectorConstants.java
- Git tree state: captured
- Evidence fingerprint: 62cdcc2842aa763cf19641443d1339bc7d449867c9d24443687eee3158e89c47

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
