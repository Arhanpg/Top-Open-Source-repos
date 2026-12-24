# awslabs/aws-greengrass-labs-iot-pubsub-sdk-for-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-iot-pubsub-sdk-for-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:27:55+00:00

## Project purpose

This document provides information about the AWS IoT Greengrass PubSub SDK for Python.

## Why this project is used

AWS IoT Greengrass PubSub SDK for Python

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/gg-pubsub-sdk-component-template/src/main.py, samples/gg-pubsub-sdk-component-template/src/pubsub_message_handlers/my_sensor_message_handler.py, samples/gg-pubsub-sdk-component-template/src/pubsub_message_handlers/my_system_message_handler.py, awsgreengrasspubsubsdk/__init__.py

## Setup and usage

- Getting Started: The easiest way to get started is to build and deploy the AWS IoT Greengrass PubSub SDK component template described in the Samples directory.
- Getting Started: For new users just starting out with AWS IoT Greengrass or those that want to see a more detailed example of using the SDK to deploy multiple components that we recommend running through the workshop Build a Distributed IoT Application with the AWS IoT Greengrass PubSub SDK where you build a Smart Factory IoT application using the AWS IoT Greengras
- Usage and Code Examples: Once the AWS IoT Greengrass PubSub SDK is deployed with an AWS IoT Greengrass Component, you can route messages to your application logic via user defined Message Handlers that you register with the SDK
- Usage and Code Examples: A production ready AWS IoT Greengrass component template and more detailed examples are provided in the Samples directory.
- Usage and Code Examples: The SDK defines the following required message format (with more details provided in the Developer Guide
- Usage and Code Examples: "sdk_version": "0.1.4",
- Usage and Code Examples: "message_id": "20220403170948930231",
- Usage and Code Examples: "route": "MyPubSubMessageHandler.pubsub_message_route_target",

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-iot-pubsub-sdk-for-python/blob/main/README.md
- README SHA: db76ac6376173524dbeccce4bb6477642f673de0
- Manifests: setup.py
- Sampled source files: samples/gg-pubsub-sdk-component-template/src/main.py, samples/gg-pubsub-sdk-component-template/src/pubsub_message_handlers/my_sensor_message_handler.py, samples/gg-pubsub-sdk-component-template/src/pubsub_message_handlers/my_system_message_handler.py
- Git tree state: captured
- Evidence fingerprint: 7fd786212d103f6a1ae6c5f6332c898f9e90cd083eed2cdaffaf7754b50b0224

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
