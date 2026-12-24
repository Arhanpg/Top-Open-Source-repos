# awslabs/aws-glue-schema-registry

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-glue-schema-registry
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:05:32+00:00

## Project purpose

**AWS Glue Schema Registry** provides a solution for customers to centrally discover, control and evolve schemas while ensuring data produced was validated by registered schemas. **AWS Glue Schema Registry Library** offers Serializers and Deserializers that plug-in with Glue Schema Registry.

## Why this project is used

AWS Glue Schema Registry Client library provides serializers / de-serializers for applications to integrate with AWS Glue Schema Registry Service. The library currently supports Avro, JSON and Protobuf data formats. See https://docs.aws.amazon.com/glue/latest/dg/schema-registry.html to get started.

## Core features

- Messages/records are serialized on producer front and deserialized on the consumer front by using: Messages/records are serialized on producer front and deserialized on the consumer front by using
  - Evidence: README.md#Features
- Support for three data formats: AVRO, JSON (with JSON Schema Draft04, Draft06, Draft07), and Protocol Buffers (Protobuf syntax versions 2 and 3).: Support for three data formats: AVRO, JSON (with JSON Schema Draft04, Draft06, Draft07), and Protocol Buffers (Protobuf syntax versions 2 and 3).
  - Evidence: README.md#Features
- Kafka Streams support for AWS Glue Schema Registry.: Kafka Streams support for AWS Glue Schema Registry.
  - Evidence: README.md#Features
- Records can be compressed to reduce message size.: Records can be compressed to reduce message size.
  - Evidence: README.md#Features
- An inbuilt local in-memory cache to save calls to AWS Glue Schema Registry. The schema version id for a schema: An inbuilt local in-memory cache to save calls to AWS Glue Schema Registry. The schema version id for a schema
  - Evidence: README.md#Features
- Auto registration of schema can be enabled for any new schema to be auto-registered.: Auto registration of schema can be enabled for any new schema to be auto-registered.
  - Evidence: README.md#Features
- For Schemas, Evolution check is performed while registering.: For Schemas, Evolution check is performed while registering.
  - Evidence: README.md#Features
- Migration from a third party Schema Registry.: Migration from a third party Schema Registry.
  - Evidence: README.md#Features
- Flink support for: Flink support for
  - Evidence: README.md#Features
- Kafka Connect support for AWS Glue Schema Registry.: Kafka Connect support for AWS Glue Schema Registry.
  - Evidence: README.md#Features

## Technology stack

- Languages: Java, C#, C, CMake, Shell, Python, SWIG, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-kinesis-client, amazon-kinesis-producer, apache-client, avro, avro-compiler, avro-ipc, avro-maven-plugin, awaitility, aws-json-protocol, bom, central-publishing-maven-plugin, classgraph, commons-cli, commons-compress, commons-lang3, connect-api, connect-json, everit-json-schema, flink-avro, flink-streaming-java_2.11, glue, guava, hamcrest, hamcrest-all, ion-java, jackson-bom, jackson-core, jackson-databind, jackson-dataformat-cbor, jacoco-maven-plugin, json, junit, junit-jupiter, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, junit-platform-commons, junit-platform-surefire-provider, kafka-clients, kafka-streams, kafka_${kafka.scala.version}, kinesis, localstack-utils, log4j-1.2-api, log4j-api, log4j-core, log4j-slf4j-impl, lombok, lz4-java, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-source-plugin, maven-surefire-plugin, mbknor-jackson-jsonschema_${kafka.scala.version}, mockito-core, mockito-inline, mockito-junit-jupiter, netty-bom, podam, powermock-reflect, protobuf-java, scala-library, schema-registry-build-tools, schema-registry-common, schema-registry-examples, schema-registry-flink-serde, schema-registry-kafkaconnect-converter, schema-registry-parent, schema-registry-serde, slf4j-api, slf4j-simple, templating-maven-plugin, url-connection-client
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroDeserializationSchema.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSchemaCoder.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSchemaCoderProvider.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSerializationSchema.java

## Setup and usage

- Getting Started: 1. **Sign up for AWS** &mdash; Before you begin, you need an AWS account. For more information about creating an AWS
- Getting Started: account and retrieving your AWS credentials, see AWS Account and Credentials in the AWS SDK for Java Developer Guide.
- Getting Started: 1. **Sign up for AWS Glue Schema Registry** &mdash; Go to the AWS Glue Schema Registry console to sign up for the
- Getting Started: service and create an AWS Glue Schema Registry. For more information, see [Getting Started with Glue Schema
- Getting Started: Registry](https://docs.aws.amazon.com/glue/latest/dg/schema-registry-gs.html) in the AWS Glue Developer Guide.
- Getting Started: 1. **Minimum requirements** &mdash; To use the AWS Glue Schema Registry, you'll need **Java > 1.8 and < Java 15**.

## Limitations and caveats

- Providing Compatibility Setting for Schema: Registry Description can be provided by setting this property -
- Providing Compatibility Setting for Schema: properties.put(AWSSchemaRegistryConstants.COMPATIBILITY_SETTING, Compatibility.FULL); // Pass a compatibility mode. If not passed, uses Compatibility.BACKWARD
- Security issue notifications: If you discover a potential security issue in this project we ask that you notify AWS/Amazon Security via our vulnerability reporting page. Please do **not** create a public github issue.

## Evidence and provenance

- README: https://github.com/awslabs/aws-glue-schema-registry/blob/master/README.md
- README SHA: db436b5934789e1eb192052f34df2f0e8486f747
- Manifests: pom.xml, avro-flink-serde/pom.xml, avro-kafkaconnect-converter/pom.xml, build-tools/pom.xml, common/pom.xml, examples/pom.xml
- Sampled source files: avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroDeserializationSchema.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSchemaCoder.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSchemaCoderProvider.java, avro-flink-serde/src/main/java/com/amazonaws/services/schemaregistry/flink/avro/GlueSchemaRegistryAvroSerializationSchema.java
- Git tree state: captured
- Evidence fingerprint: f6415e8e60ab1c678b6bac1370eb82b0b732b19efb7cfa64ed9db0e485ae1619

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
