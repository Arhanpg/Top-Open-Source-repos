# awslabs/aws-iot-device-client

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-device-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:41:25+00:00

## Project purpose

**Notice:** Previously available images are no longer available in the public gallery and will need to be built manually. **Notice:** Running the AWS IoT Device Client will incur usage of AWS IoT services, and is likely to incur charges on your AWS account. Please refer the pricing pages for AWS IoT Core, AWS IoT Device Management, and AWS IoT Device Defender for more details.

## Why this project is used

The AWS IoT Device Client provides device-side functionality for AWS IoT Services.

## Core features

- The base client handles MQTT connectivity with AWS IoT core - it enables your IoT device to automatically: The base client handles MQTT connectivity with AWS IoT core - it enables your IoT device to automatically
  - Evidence: README.md#Current Capabilities
- The client-side Jobs feature enables you to execute remote actions on your device when you use the Jobs feature of: The client-side Jobs feature enables you to execute remote actions on your device when you use the Jobs feature of
  - Evidence: README.md#Current Capabilities
- The client-side Secure Tunneling feature enables secure, privileged access to your IoT device when you use the: The client-side Secure Tunneling feature enables secure, privileged access to your IoT device when you use the
  - Evidence: README.md#Current Capabilities
- The client-side Device Defender feature enables you to collect standard Device Side Metrics when you use the [Rules: The client-side Device Defender feature enables you to collect standard Device Side Metrics when you use the [Rules
  - Evidence: README.md#Current Capabilities
- The client-side Fleet Provisioning feature enables you to replace provisional credentials with device-specific ones: The client-side Fleet Provisioning feature enables you to replace provisional credentials with device-specific ones
  - Evidence: README.md#Current Capabilities
- The client-side Named Shadows feature enables you to control your IoT device using AWS IoT Named Shadows. Shadows can store your device's state information and : The client-side Named Shadows feature enables you to control your IoT device using AWS IoT Named Shadows. Shadows can store your device's state information and make it available to your device, AWS IoT services, your custom apps and other AWS services whether the device is online and connected to AWS IoT or not.
  - Evidence: README.md#Current Capabilities
- Jobs Feature Readme: Jobs Feature Readme
  - Evidence: README.md#AWS IoT Features
- Fleet Provisioning Feature Readme: Fleet Provisioning Feature Readme
  - Evidence: README.md#AWS IoT Features
- Device Defender Feature Readme: Device Defender Feature Readme
  - Evidence: README.md#AWS IoT Features
- Secure Tunneling Feature Readme: Secure Tunneling Feature Readme
  - Evidence: README.md#AWS IoT Features
- Named Shadow Feature Readme: Named Shadow Feature Readme
  - Evidence: README.md#AWS IoT Features
- Sensor Publish Feature: Sensor Publish Feature
  - Evidence: README.md#AWS IoT Features
- Provisioning with Secure Elements Feature: Provisioning with Secure Elements Feature
  - Evidence: README.md#AWS IoT Features

## Technology stack

- Languages: C++, Shell, CMake, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/main.cpp, source/samples/sensor-publish/example-server-cpp/main.cpp, .github/build.sh, .github/docker-images/entry-script.sh

## Setup and usage

- Installation: + Minimum Requirements
- Installation: + Building from source
- Installation: + Advanced Compilation
- Quick Start: The following commands should work for most users when you plan to run the AWS IoT Device Client on the same machine
- Quick Start: that you're performing the compilation on:

## Limitations and caveats

- List of Supported Platforms: The AWS IoT Device Client is currently compatible with x86_64, aarch64, armv7l, mips32, ppc64, and ppc64le architectures and common Linux software environments (Debian, Ubuntu, and RHEL).
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-device-client/blob/main/README.md
- README SHA: 96cedea9a03c688255d60d144461e48ff6fda3a4
- Manifests: CMakeLists.txt, integration-tests/CMakeLists.txt, test/CMakeLists.txt, .github/docker-images/Dockerfile, source/samples/sensor-publish/CMakeLists.txt, .github/docker-images/integration-tests/amazonlinux/Dockerfile
- Sampled source files: source/main.cpp, source/samples/sensor-publish/example-server-cpp/main.cpp, .github/build.sh, .github/docker-images/entry-script.sh
- Git tree state: captured
- Evidence fingerprint: 3d60cf17cc5f545973d1f2fd1ac2020cd4e45d60046b78aaa1b723c4c428c071

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
