# aws/aws-iot-device-sdk-cpp-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-cpp-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:09:31+00:00

## Project purpose

The AWS IoT Device SDK for C++ v2 connects your C++ applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, Fleet Provisioning, and Commands.

## Why this project is used

Next generation AWS IoT Client SDK for C++ using the AWS Common Runtime

## Core features

- Integrated service clients for AWS IoT Core services: Integrated service clients for AWS IoT Core services
  - Evidence: README.md#Features
- Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0: Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0
  - Evidence: README.md#Features
- Support for multiple authentication methods and connection types: Support for multiple authentication methods and connection types
  - Evidence: README.md#Features
- Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery: Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, Python, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/greengrass/basic_discovery/main.cpp, samples/greengrass/ipc/main.cpp, samples/mqtt/mqtt5_aws_websocket/main.cpp, samples/mqtt/mqtt5_custom_auth_signed/main.cpp

## Setup and usage

- Installation: The recommended way to use the AWS IoT Device SDK for C++ v2 in your project is to build it from source.
- Getting Started: To get started with the AWS IoT Device SDK for C++ v2:
- Getting Started: 1. **Build the SDK** - See the Installation section for build instructions
- Getting Started: 2. **Choose your connection method** - The SDK supports multiple authentication methods including X.509 certificates, AWS credentials, and custom authentication. MQTT5 User Guide connection section provides more guidance
- Getting Started: 3. **Follow a complete example** - Check out the samples directory
- Getting Started: 4. **Learn MQTT5 features** - For advanced usage and configuration options, see the MQTT5 User Guide

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-cpp-v2/blob/main/README.md
- README SHA: 8fba66c438c42d84496e4ae8720de0663dd928e0
- Manifests: CMakeLists.txt, commands/CMakeLists.txt, devicedefender/CMakeLists.txt, discovery/CMakeLists.txt, eventstream_rpc/CMakeLists.txt, greengrass_ipc/CMakeLists.txt
- Sampled source files: samples/greengrass/basic_discovery/main.cpp, samples/greengrass/ipc/main.cpp, samples/mqtt/mqtt5_aws_websocket/main.cpp, samples/mqtt/mqtt5_custom_auth_signed/main.cpp
- Git tree state: captured
- Evidence fingerprint: b0fe8cfd8714fdc00e894252c38c7c07ef0c9f2a31d200f4eabb01b16c96c056

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
