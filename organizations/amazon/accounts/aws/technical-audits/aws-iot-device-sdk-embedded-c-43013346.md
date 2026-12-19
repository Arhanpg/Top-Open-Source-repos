# aws/aws-iot-device-sdk-embedded-C

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-embedded-C
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:25:02+00:00

## Project purpose

The AWS IoT Device SDK for Embedded C (C-SDK) is a collection of C source files under the MIT open source license that can be used in embedded applications to securely connect IoT devices to AWS IoT Core. It contains MQTT client, HTTP client, JSON Parser, AWS IoT Device Shadow, AWS IoT Jobs, and AWS IoT Device Defender libraries. This SDK is distributed in source form, and can be built into customer firmware along with application code, other libraries and an operating system (OS) of your choice. These libraries are only dependent on standard C libraries, so they can be ported to various OS's - from embedded Real Time Operating Systems (RTOS) to Linux/Mac/Windows. You can find sample usage of C-SDK libraries on POSIX systems using OpenSSL (e.g. Linux demos in this repository), and on FreeRTOS using mbedTLS (e.g. FreeRTOS demos in FreeRTOS repository).

## Why this project is used

SDK for connecting to AWS IoT from a device using embedded C.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: demos/http/common/src/http_demo_s3_utils.c, demos/http/common/src/http_demo_url_utils.c, demos/http/common/src/http_demo_utils.c, demos/http/common/src/presigned_urls_gen.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-embedded-C/blob/main/README.md
- README SHA: 55238948f5b5fdef1a2ab7181c31ee3bc6f880dc
- Manifests: CMakeLists.txt, demos/CMakeLists.txt, integration-test/CMakeLists.txt, libraries/CMakeLists.txt, platform/CMakeLists.txt, integration-test/http/CMakeLists.txt
- Sampled source files: demos/http/common/src/http_demo_s3_utils.c, demos/http/common/src/http_demo_url_utils.c, demos/http/common/src/http_demo_utils.c, demos/http/common/src/presigned_urls_gen.py
- Git tree state: captured
- Evidence fingerprint: 277bb27ffd573e78cce99566434c5b25a9e5aa9d664b5d40d9d3c4415e1c4289

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
