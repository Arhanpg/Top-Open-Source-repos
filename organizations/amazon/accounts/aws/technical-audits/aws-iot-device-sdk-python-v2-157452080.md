# aws/aws-iot-device-sdk-python-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-python-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:36:16+00:00

## Project purpose

The AWS IoT Device SDK for Python v2 connects your Python applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, and Fleet Provisioning.

## Why this project is used

Next generation AWS IoT Client SDK for Python using the AWS Common Runtime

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

- Languages: Python, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .builder/actions/crt-ci-test.py, awsiot/__init__.py, awsiot/_iot_metrics.py, awsiot/eventstreamrpc.py

## Setup and usage

- Installation: The recommended way to use the AWS IoT Device SDK for Python v2 in your project is to install it from PyPI.
- Getting Started: To get started with the AWS IoT Device SDK for Python v2:
- Getting Started: 1. **Install the SDK** - See the Installation section for installation details
- Getting Started: 2. **Choose your connection method** - The SDK supports multiple authentication methods including X.509 certificates, AWS credentials, and custom authentication. MQTT5 User Guide connection section and MQTT5 X509 sample provide more guidance
- Getting Started: 3. **Follow a complete example** - Check out the samples directory
- Getting Started: 4. **Learn MQTT5 features** - For advanced usage and configuration options, see the MQTT5 User Guide

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-python-v2/blob/main/README.md
- README SHA: 1036cecfe0491269e1aa4ff94c8bb07442fdc888
- Manifests: setup.py
- Sampled source files: .builder/actions/crt-ci-test.py, awsiot/__init__.py, awsiot/_iot_metrics.py, awsiot/eventstreamrpc.py
- Git tree state: captured
- Evidence fingerprint: b6a099548043a777dc83775f48ead43d43bb689e1df2d65e400f5343fa101aed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
