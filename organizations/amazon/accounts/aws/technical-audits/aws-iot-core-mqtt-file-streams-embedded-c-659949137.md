# aws/aws-iot-core-mqtt-file-streams-embedded-c

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-core-mqtt-file-streams-embedded-c
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:15:42+00:00

## Project purpose

In AWS IoT, a **stream** is a publicly addressable resource that is an abstraction for a list of files that can be transferred to an IoT device. Using MQTT file streams library, files from a stream can be transfer to an IoT device. The file is transferred using MQTT protocol. It supports both JSON and CBOR format to send requests and receive data.

## Why this project is used

In AWS IoT, a **stream** is a publicly addressable resource that is an abstraction for a list of files that can be transferred to an IoT device. Using MQTT file streams library, files from a stream can be transfer to an IoT device. The file is transferred using MQTT protocol. It supports both JSON and CBOR format to send requests and receive data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, CMake, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/include/MQTTFileDownloader.h, source/include/MQTTFileDownloader_base64.h, source/include/MQTTFileDownloader_cbor.h, source/include/MQTTFileDownloader_defaults.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Prerequisites: - For running unit tests
- Platform Prerequisites: - C90 compiler like gcc
- Platform Prerequisites: - CMake 3.13.0 or later
- Platform Prerequisites: - Ruby 2.0.0 or later is additionally required for the Unity test framework
- Platform Prerequisites: - For running the coverage target, gcov is additionally required.
- Security: See SECURITY for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-core-mqtt-file-streams-embedded-c/blob/main/README.md
- README SHA: f928cd37413689c35d25dbe330f5ba4e8c8a04aa
- Manifests: CMakeLists.txt, test/CMakeLists.txt, test/unit-test/CMakeLists.txt
- Sampled source files: source/include/MQTTFileDownloader.h, source/include/MQTTFileDownloader_base64.h, source/include/MQTTFileDownloader_cbor.h, source/include/MQTTFileDownloader_defaults.h
- Git tree state: captured
- Evidence fingerprint: 0f621ea5e854b7c2f723155f6f188e151749257b79ab4aad4e3f3b62a4ccdc62

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
