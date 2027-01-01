# aws/keyspaces-streams-kinesis-adapter

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/keyspaces-streams-kinesis-adapter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:04:15+00:00

## Project purpose

Keyspaces Streams Kinesis Adapter implements the Amazon Kinesis interface so that your application can use Amazon Kinesis Client Library \(KCL\) to consume and process change events from a Keyspaces Table Stream. You can get started in minutes using *Maven*.

## Why this project is used

Keyspaces Streams Kinesis Adapter implements the Amazon Kinesis interface so that your application can use Amazon Kinesis Client Library \(KCL\) to consume and process change events from a Keyspaces Table Stream. You can get started in minutes using *Maven*.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, central-publishing-maven-plugin, cloudwatch, dynamodb, hamcrest-all, jackson-datatype-jsr310, junit, junit-jupiter-api, junit-jupiter-params, keyspaces-streams-kinesis-adapter, keyspacesstreams, kinesis, lombok, maven-compiler-plugin, maven-dependency-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, sqlite4java
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/software/amazon/keyspaces/streamsadapter/adapter/KeyspacesStreamsClientRecord.java, src/software/amazon/keyspaces/streamsadapter/adapter/KeyspacesStreamsGetRecordsResponseAdapter.java, src/software/amazon/keyspaces/streamsadapter/AmazonKeyspacesStreamsAdapterClient.java, src/software/amazon/keyspaces/streamsadapter/common/KeyspacesStreamsRequestsBuilder.java

## Setup and usage

- Getting Started: • **Sign up for AWS** - Before you begin, you need an AWS account. Please see the [AWS Account and Credentials][6] section of the developer guide for information about how to create an AWS account and retrieve your AWS credentials.
- Getting Started: • **Setup access to Amazon Keyspaces** - Please review [Amazon Keyspaces Access Setup][7] to gain access to Amazon Keyspaces as well as information about creation and management of Keyspaces and Tables.
- Getting Started: • **Enable Change Data Capture** - Please review [Keyspaces Change Data Capture Developer Guide][3] to enable change data capture on your table that creates the Stream that provides your application with change events.
- Getting Started: • **Minimum requirements** - To utilize this library, your application will need to be on Java 8+. Additionally, your maven version for builds should be 3.0.0+.
- Getting Started: • **Install the Keyspaces Streams Kinesis Adapter** - You can build and install Keyspaces Streams Kinesis Adapter to use in your application by following the guidelines in either "Add Maven Dependency" or "Building From Source" sections.
- Getting Started: • **Build your first application** - Please review [Keyspaces Streams Kinesis Adapter Details][8] and [Keyspaces Streams Kinesis Adapter Developer Guide][9] that will help you build first application using this adapter.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/keyspaces-streams-kinesis-adapter/blob/main/README.md
- README SHA: f36b0b2c5c03e54f09820438557feac215226f5a
- Manifests: pom.xml
- Sampled source files: src/software/amazon/keyspaces/streamsadapter/adapter/KeyspacesStreamsClientRecord.java, src/software/amazon/keyspaces/streamsadapter/adapter/KeyspacesStreamsGetRecordsResponseAdapter.java, src/software/amazon/keyspaces/streamsadapter/AmazonKeyspacesStreamsAdapterClient.java, src/software/amazon/keyspaces/streamsadapter/common/KeyspacesStreamsRequestsBuilder.java
- Git tree state: captured
- Evidence fingerprint: 44c9a30e14f18e9dda38746bd33fea8b6fe637988f8c8a3edcbf7dfbefc694a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
