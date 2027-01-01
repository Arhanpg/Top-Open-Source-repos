# aws/personalize-kafka-connector

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/personalize-kafka-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:37:28+00:00

## Project purpose

Amazon Personalize is a fully managed machine learning service that uses your data to generate item recommendations for your users. When you import data, you can choose to import records in bulk, or with our real-time APIs. For customers that use Kafka, we've set up the Amazon Personalize Kafka Connector to send real-time data from kafka topics to your Amazon Personalize Dataset.

## Why this project is used

Amazon Personalize is a fully managed machine learning service that uses your data to generate item recommendations for your users. When you import data, you can choose to import records in bulk, or with our real-time APIs. For customers that use Kafka, we've set up the Amazon Personalize Kafka Connector to send real-time data from kafka topics to your Amazon Personalize Dataset.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-java-sdk-personalizeevents, aws-java-sdk-sts, connect-api, connect-runtime, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, kafka-connect-personalize, maven-assembly-plugin, maven-compiler-plugin, maven-surefire-plugin, mockito-core, mockito-inline, mockito-junit-jupiter
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/aws/auth/AssumeRoleCredentialsProvider.java, src/main/java/com/aws/config/PersonalizeSinkConfig.java, src/main/java/com/aws/config/validators/ArnValidator.java, src/main/java/com/aws/config/validators/PersonalizeCredentialsProviderValidator.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/personalize-kafka-connector/blob/main/README.md
- README SHA: 110b9b631fd9280514cff38e1763868f05e6a12d
- Manifests: pom.xml
- Sampled source files: src/main/java/com/aws/auth/AssumeRoleCredentialsProvider.java, src/main/java/com/aws/config/PersonalizeSinkConfig.java, src/main/java/com/aws/config/validators/ArnValidator.java, src/main/java/com/aws/config/validators/PersonalizeCredentialsProviderValidator.java
- Git tree state: captured
- Evidence fingerprint: bf69d8064a9f9d2e2fda7cb5040c324752c1fa9125bc0f0da62f26fd6b02c5d7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
