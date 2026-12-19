# aws/aws-iot-device-embedded-c-sdk-for-zephyr

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-embedded-c-sdk-for-zephyr
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:17:34+00:00

## Project purpose

This repository is a port of AWS IoT Device SDK for Embedded C (C-SDK) for Zephyr RTOS. The AWS IoT Device SDK for Embedded C (C-SDK) is a collection of C source files under the MIT open source license that can be used in embedded applications to securely connect IoT devices to AWS IoT Core. It contains MQTT client, HTTP client, JSON Parser, and AWS IoT Device Shadow libraries. See https://github.com/aws/aws-iot-device-sdk-embedded-C for main documentation.

## Why this project is used

This repository is a port of AWS IoT Device SDK for Embedded C (C-SDK) for Zephyr RTOS. The AWS IoT Device SDK for Embedded C (C-SDK) is a collection of C source files under the MIT open source license that can be used in embedded applications to securely connect IoT devices to AWS IoT Core. It contains MQTT client, HTTP client, JSON Parser, and AWS IoT Device Shadow libraries. See https://github.com/aws/aws-iot-device-sdk-embedded-C for main documentation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demos/http/http_mutual_auth/src/main.c, demos/http/http_plaintext/src/main.c, demos/mqtt/mqtt_basic_tls/src/main.c, demos/mqtt/mqtt_mutual_auth/src/main.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-embedded-c-sdk-for-zephyr/blob/main/README.md
- README SHA: 0b4cb28e24b42bdd14e6b8d7e941778135b6e306
- Manifests: demos/http/http_mutual_auth/CMakeLists.txt, demos/http/http_plaintext/CMakeLists.txt, demos/mqtt/mqtt_basic_tls/CMakeLists.txt, demos/mqtt/mqtt_mutual_auth/CMakeLists.txt, demos/mqtt/mqtt_plaintext/CMakeLists.txt, demos/mqtt_agent/mqtt_agent_demo/CMakeLists.txt
- Sampled source files: demos/http/http_mutual_auth/src/main.c, demos/http/http_plaintext/src/main.c, demos/mqtt/mqtt_basic_tls/src/main.c, demos/mqtt/mqtt_mutual_auth/src/main.c
- Git tree state: captured
- Evidence fingerprint: b7ec30e0d58670e6076b8baf0aba519cf2b18f9cd5efb98ec9e8258d5ea8716a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
