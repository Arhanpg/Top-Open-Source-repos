# aws/aws-iot-fleetwise-edge

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-fleetwise-edge
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:27:51+00:00

## Project purpose

> [!NOTE] > AWS IoT FleetWise is no longer open to new customers. > Explore the > Guidance for Connected Mobility on AWS > on how to build a solution with capabilities similar to AWS IoT FleetWise alongside the Reference > Implementation for AWS IoT FleetWise ("FWE"),

## Why this project is used

Reference Implementation for AWS IoT FleetWise

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Shell, CMake, Java, Inno Setup, Dockerfile, BitBake, C, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.cpp, tools/can-to-someip/main.cpp, src/AaosVhalSource.cpp, src/ActuatorCommandManager.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- FWE Deployment & Supported Platforms: The functional flexibility of FWE and its use of dynamic memory allocation means that it cannot
- FWE Deployment & Supported Platforms: reside in the real-time safety vehicle ECUs. FWE must also be connected to the internet and
- FWE Deployment & Supported Platforms: preferably has access to a "good" portion of vehicle ECU data. OEMs have the flexibility to decide
- FWE Deployment & Supported Platforms: where they can deploy their Edge Agent binary. Possible options include (if present):
- FWE Deployment & Supported Platforms: 1. Vehicle Gateway such as the
- FWE Deployment & Supported Platforms: 3. Vehicle's High Performance Computer
- FWE Deployment & Supported Platforms: 4. Telecommunication Control Unit
- FWE Deployment & Supported Platforms: FWE was built and tested on 64-bit architectures. It has been tested on both ARM and X86 multicore

## Evidence and provenance

- README: https://github.com/aws/aws-iot-fleetwise-edge/blob/main/README.md
- README SHA: b5057b78a0868ced6edd96d8d4def641a19c75f7
- Manifests: CMakeLists.txt, pyproject.toml, examples/CMakeLists.txt, examples/custom_function/CMakeLists.txt, examples/mqtt_pub_sub/CMakeLists.txt, examples/network_agnostic_actuator_commands/CMakeLists.txt
- Sampled source files: src/main.cpp, tools/can-to-someip/main.cpp, src/AaosVhalSource.cpp, src/ActuatorCommandManager.cpp
- Git tree state: captured
- Evidence fingerprint: 7b487bbb6f42da43514d1b09b849b17ec304408c1dca7c897089f8fda0f4fe03

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
