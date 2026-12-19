# aws/aws-iot-device-sdk-swift

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-swift
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:25:58+00:00

## Project purpose

The AWS IoT Device SDK for Swift connects your Swift applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, and Fleet Provisioning.

## Why this project is used

The AWS IoT Device SDK for Swift connects your Swift applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, and Fleet Provisioning.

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

- Languages: Swift, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .builder/actions/crt-ci-prep-xcodebuild.py, .builder/actions/crt-ci-prep.py, .builder/actions/xcode-tests.py, Package.swift

## Setup and usage

- Installation: Add the AWS IoT Device SDK for Swift package as a dependency to your application.
- Getting Started: To get started with the AWS IoT Device SDK for Swift:
- Getting Started: 1. **Add the SDK to your project** - See the Installation section for dependency details
- Getting Started: 2. **Choose your connection method** - The SDK supports multiple authentication methods including X.509 certificates, AWS credentials, and custom authentication. MQTT5 User Guide provides more guidance
- Getting Started: 3. **Follow a complete example** - Check out the Samples directory
- Getting Started: 4. **Learn MQTT5 features** - For advanced usage and configuration options, see the MQTT5 User Guide

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-swift/blob/main/README.md
- README SHA: 32ee6d51b3e431c3f03f86084f957d448ab6c487
- Manifests: Scripts/DeviceFarmScripts/requirements.txt
- Sampled source files: .builder/actions/crt-ci-prep-xcodebuild.py, .builder/actions/crt-ci-prep.py, .builder/actions/xcode-tests.py, Package.swift
- Git tree state: captured
- Evidence fingerprint: c669ae7ce6338f1adc0190da05ccb06e3800b2e14f1b834fd05e027cc4436df4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
