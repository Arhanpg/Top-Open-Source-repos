# aws/aws-iot-device-sdk-java-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-java-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:28:46+00:00

## Project purpose

The AWS IoT Device SDK for Java v2 connects your Java applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, Fleet Provisioning, and Commands.

## Why this project is used

Next generation AWS IoT Client SDK for Java using the AWS Common Runtime

## Core features

- Integrated service clients for AWS IoT Core services: Integrated service clients for AWS IoT Core services
  - Evidence: README.md#Features
- Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0: Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0
  - Evidence: README.md#Features
- Support for multiple authentication methods and connection types: Support for multiple authentication methods and connection types
  - Evidence: README.md#Features
- Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery: Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery
  - Evidence: README.md#Features
- Android support: Android support
  - Evidence: README.md#Features

## Technology stack

- Languages: Java, Python, Shell, Kotlin
- Frameworks/libraries: Unknown / not established
- Dependency names: GreengrassDiscovery, aws-crt, aws-iot-device-sdk, build-helper-maven-plugin, central-publishing-maven-plugin, gson, iot, iotjobsdataplane, json, junit-jupiter-api, junit-jupiter-engine, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, maven-surefire-plugin, sdk, slf4j-api, sts, versions-maven-plugin
- Build/package tools: Gradle build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: android/iotdevicesdk/src/androidTest/java/software/amazon/awssdk/iotdevicesdk/ExampleInstrumentedTest.java, android/iotdevicesdk/src/main/java/software/amazon/awssdk/iot/AndroidKeyChainHandlerBuilder.java, samples/Android/AndroidKeyChainPubSub/src/main/java/androidkeychainpubsub/AndroidKeyChainPubSub.java, samples/Android/app/src/androidTest/java/software/amazon/awssdk/iotsamples/ExampleInstrumentedTest.kt

## Setup and usage

- Installation: The recommended way to use the AWS IoT Device SDK for Java v2 in your project is to consume it from Maven Central.
- Getting Started: To get started with the AWS IoT Device SDK for Java v2:
- Getting Started: 1. Add the SDK to your project - See the Installation section for Maven dependency details
- Getting Started: 2. Choose your connection method - The SDK supports multiple authentication methods including X.509 certificates, AWS credentials, and custom authentication. MQTT5 User Guide connection section and MQTT5 X509 sample provide more guidance
- Getting Started: 3. Follow a complete example - Check out the samples directory
- Getting Started: 4. Learn MQTT5 features - For advanced usage and configuration options, see the MQTT5 User Guide

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-java-v2/blob/main/README.md
- README SHA: 5f8d1903a620a06af56be33152ae0b655083313f
- Manifests: pom.xml, android/build.gradle, sdk/pom.xml, android/iotdevicesdk/build.gradle, samples/Android/app/build.gradle, samples/Greengrass/Discovery/pom.xml
- Sampled source files: android/iotdevicesdk/src/androidTest/java/software/amazon/awssdk/iotdevicesdk/ExampleInstrumentedTest.java, android/iotdevicesdk/src/main/java/software/amazon/awssdk/iot/AndroidKeyChainHandlerBuilder.java, samples/Android/AndroidKeyChainPubSub/src/main/java/androidkeychainpubsub/AndroidKeyChainPubSub.java, samples/Android/app/src/androidTest/java/software/amazon/awssdk/iotsamples/ExampleInstrumentedTest.kt
- Git tree state: captured
- Evidence fingerprint: 331f65487f0a78ec7decd726c9abba8dfe33aeb9c26f4a0f6cccc16dda6271ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
