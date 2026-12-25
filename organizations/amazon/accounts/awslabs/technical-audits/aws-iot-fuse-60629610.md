# awslabs/aws-iot-fuse

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-fuse
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:04:44+00:00

## Project purpose

The AWS IoT FUSE client is a Java application that provides easy access to the AWS IoT service through Filesystem in Userspace (FUSE). It supports access to AWS IoT things, certificates, policies, rules, shadow documents and MQTT pub/sub messages. Unlike the AWS CLI, the FUSE client exposes access through the UNIX filesystem interface, so users don't need to memorize or type complex commands. For example, to list all of the things under an AWS account, you just type ls things.

## Why this project is used

A FUSE filesystem to interact with AWS IoT service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-iot-device-sdk-java, aws-iot-fuse, aws-java-sdk-core, aws-java-sdk-iot, exec-maven-plugin, fuse-jna, maven-assembly-plugin, maven-compiler-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazonaws/services/iot/client/fuse/AwsIot.java, src/main/java/com/amazonaws/services/iot/client/fuse/CommandArguments.java, src/main/java/com/amazonaws/services/iot/client/fuse/FuseIotFS.java, src/main/java/com/amazonaws/services/iot/client/fuse/MessageListener.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-fuse/blob/master/README.md
- README SHA: 6847db1c73aba019b94403ed4afd7a9c3a70b260
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazonaws/services/iot/client/fuse/AwsIot.java, src/main/java/com/amazonaws/services/iot/client/fuse/CommandArguments.java, src/main/java/com/amazonaws/services/iot/client/fuse/FuseIotFS.java, src/main/java/com/amazonaws/services/iot/client/fuse/MessageListener.java
- Git tree state: captured
- Evidence fingerprint: 0b3b1d5f513064b9b01d2018c20b384bb4bdc1b5a1653ff00affa79bd14ef1d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
