# GoogleCloudPlatform/cloud-iot-stream-processing-dynamic-schema

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-iot-stream-processing-dynamic-schema
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:17:11+00:00

## Project purpose

This repository holds source code for the reference implementation of the dynamic data processor explained in [Dynamic Schema Mapping for IoT streaming ingestion](https://cloud.google.com/architecture/dynamic-schema-mapping-iot-streaming-ingestion#provision_the_processor) reference guide.

## Why this project is used

This repository holds source code for the reference implementation of the dynamic data processor explained in [Dynamic Schema Mapping for IoT streaming ingestion](https://cloud.google.com/architecture/dynamic-schema-mapping-iot-streaming-ingestion#provision_the_processor) reference guide.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Python, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: ${flink.artifact.name}, beam-runners-direct-java, beam-runners-google-cloud-dataflow-java, beam-runners-jet, beam-runners-portability-java, beam-runners-samza, beam-runners-spark, beam-runners-twister2, beam-sdks-java-core, beam-sdks-java-io-google-cloud-platform, beam-sdks-java-io-hadoop-file-system, cryptography, exec-maven-plugin, google-api-client, google-api-services-bigquery, google-api-services-cloudiot, google-api-services-pubsub, google-http-client, grpc-netty, guava-jdk5, hadoop-common, hamcrest-core, hamcrest-library, iot-stream-processing-with-dynmaic-schema, jackson-module-scala_2.11, joda-time, jul-to-slf4j, junit, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, nemo-compiler-frontend-beam, netty-handler, org.everit.json.schema, paho-mqtt, pyjwt, slf4j-api, slf4j-jdk14, slf4j-log4j12, spark-streaming_2.11, surefire-junit47
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/google/cloud/solutions/common/IoTCoreMessageInfo.java, src/main/java/com/google/cloud/solutions/common/PubSubMessageWithMessageInfo.java, src/main/java/com/google/cloud/solutions/common/TableRowWithMessageInfo.java, src/main/java/com/google/cloud/solutions/common/UnParsedMessage.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-iot-stream-processing-dynamic-schema/blob/main/README.md
- README SHA: 4d874a3e79e16a70239b9e26c7ca77e911e209e3
- Manifests: pom.xml, device-simulator/requirements.txt
- Sampled source files: src/main/java/com/google/cloud/solutions/common/IoTCoreMessageInfo.java, src/main/java/com/google/cloud/solutions/common/PubSubMessageWithMessageInfo.java, src/main/java/com/google/cloud/solutions/common/TableRowWithMessageInfo.java, src/main/java/com/google/cloud/solutions/common/UnParsedMessage.java
- Git tree state: captured
- Evidence fingerprint: 5d19c33b085893d46e57fe74382f8a3a1fef221650de55026897b4d48073cf26

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
