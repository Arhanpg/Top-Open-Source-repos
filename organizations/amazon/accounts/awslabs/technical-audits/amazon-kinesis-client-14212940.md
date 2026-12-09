# awslabs/amazon-kinesis-client

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-client
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:17:52+00:00

## Project purpose

> [!IMPORTANT] > ### Amazon Kinesis Client Library (KCL) 1.x will reach end-of-support on January 30, 2026 > Amazon Kinesis Client Library (KCL) 1.x will reach end-of-support on January 30, 2026. Accordingly, these versions will enter maintenance mode on April 17, 2025. During maintenance mode, AWS will provide updates only for critical bug fixes and security issues. Major versions in maintenance mode will not receive updates for new features or feature enhancements. If you’re using KCL 1.x, we recommend migrating to the latest versions. When migrating from KCL 1.x to 3.x, you will need to update interfaces and security credential providers in your application. For details about the end-of-support notice and required actions, see the following links: > * AWS Blog: Announcing end-of-support for Amazon Kinesis Client Library 1.x and Amazon Kinesis Producer Library 0.x effective January 30,

## Why this project is used

Client library for Amazon Kinesis

## Core features

- **Scalability:** KCL enables applications to scale dynamically by distributing the processing load across multiple workers. You can scale your application in or: **Scalability:** KCL enables applications to scale dynamically by distributing the processing load across multiple workers. You can scale your application in or out, manually or with auto-scaling, without worrying about load redistribution.
  - Evidence: README.md#Features
- **Load balancing:** KCL automatically balances the processing load across available workers, resulting in an even distribution of work across workers.: **Load balancing:** KCL automatically balances the processing load across available workers, resulting in an even distribution of work across workers.
  - Evidence: README.md#Features
- **Checkpointing:** KCL manages checkpointing of processed records, enabling applications to resume processing from their last sucessfully processed position.: **Checkpointing:** KCL manages checkpointing of processed records, enabling applications to resume processing from their last sucessfully processed position.
  - Evidence: README.md#Features
- **Fault tolerance:** KCL provides built-in fault tolerance mechanisms, making sure that data processing continues even if individual workers fail. KCL also prov: **Fault tolerance:** KCL provides built-in fault tolerance mechanisms, making sure that data processing continues even if individual workers fail. KCL also provides at-least-once delivery.
  - Evidence: README.md#Features
- **Handling stream-level changes:** KCL adapts to shard splits and merges that might occur due to changes in data volume. It maintains ordering by making sure th: **Handling stream-level changes:** KCL adapts to shard splits and merges that might occur due to changes in data volume. It maintains ordering by making sure that child shards are processed only after their parent shard is completed and checkpointed.
  - Evidence: README.md#Features
- **Monitoring:** KCL integrates with Amazon CloudWatch for consumer-level monitoring.: **Monitoring:** KCL integrates with Amazon CloudWatch for consumer-level monitoring.
  - Evidence: README.md#Features
- **Multi-language support:** KCL natively supports Java and enables multiple non-Java programming languages through MultiLangDaemon.: **Multi-language support:** KCL natively supports Java and enables multiple non-Java programming languages through MultiLangDaemon.
  - Evidence: README.md#Features

## Technology stack

- Languages: Java, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: ${sqlite4java.native}-linux-amd64, ${sqlite4java.native}-linux-i386, ${sqlite4java.native}-osx, DynamoDBLocal, amazon-kinesis-client, amazon-kinesis-client-multilang, amazon-kinesis-client-pom, annotations, arns, auth, aws-core, aws-java-sdk-sts, central-publishing-maven-plugin, cloudwatch, commons-beanutils, commons-collections4, commons-io, commons-lang3, dynamodb, dynamodb-enhanced, dynamodb-lock-client, guava, hamcrest-all, hamcrest-core, http-client-spi, jackson-databind, jcommander, jsr305, junit, junit-jupiter-api, junit-jupiter-params, kinesis, logback-classic, lombok, maven-checkstyle-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-failsafe-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-source-plugin, maven-surefire-plugin, mockito-all, mockito-core, mockito-junit-jupiter, netty-nio-client, opentelemetry-api, opentelemetry-bom, os-maven-plugin, proto-backwards-compatibility, protobuf-java, protobuf-maven-plugin, reactive-streams, regions, rxjava, schema-registry-common, schema-registry-serde, sdk-core, slf4j-api, spotless-maven-plugin, sqlite4java-win32-x64, sqlite4java-win32-x86, sts, templating-maven-plugin, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/coordinator/KinesisClientLibConfiguration.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/auth/KclStsAssumeRoleCredentialsProvider.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/config/AwsCredentialsProviderPropertyValueDecoder.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/config/BuilderDynaBean.java

## Setup and usage

- Getting Started: 1. **Sign up for AWS** &mdash; Before you begin, you need an AWS account. For more information about creating an AWS account and retrieving your AWS credentials, see [AWS Account and Credentials][docs-signup] in the AWS SDK for Java Developer Guide.
- Getting Started: 2. **Sign up for Amazon Kinesis** &mdash; Go to the Amazon Kinesis console to sign up for the service and create an Amazon Kinesis stream. For more information, see [Create an Amazon Kinesis Stream][kinesis-guide-create] in the Amazon Kinesis Developer Guide.
- Getting Started: 3. **Minimum requirements** &mdash; To use the Amazon Kinesis Client Library, you will need **Java 1.8+**. For more information about Amazon Kinesis Client Library requirements, see [Before You Begin][kinesis-guide-begin] in the Amazon Kinesis Developer Guide.
- Getting Started: 4. **Using the Amazon Kinesis Client Library** &mdash; The best way to get familiar with the Amazon Kinesis Client Library is to read [Use Kinesis Client Library][kinesis-guide-applications] in the Amazon Kinesis Data Streams Developer Guide. For more information on core KCL concepts, please refer to the [KCL Concepts][kinesis-client-library-concep

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-client/blob/master/README.md
- README SHA: c1999c64f2fdacc4b95eedd8eab0d4df8fc36922
- Manifests: pom.xml, amazon-kinesis-client-multilang/pom.xml, amazon-kinesis-client/pom.xml
- Sampled source files: amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/coordinator/KinesisClientLibConfiguration.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/auth/KclStsAssumeRoleCredentialsProvider.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/config/AwsCredentialsProviderPropertyValueDecoder.java, amazon-kinesis-client-multilang/src/main/java/software/amazon/kinesis/multilang/config/BuilderDynaBean.java
- Git tree state: captured
- Evidence fingerprint: 72f67c5a7cb4858c61e921f09b7da6f8e9c0573d9d58439d1faabcd042d272a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
