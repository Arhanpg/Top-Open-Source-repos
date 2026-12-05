# industrial-edge/vision-connector-sdk-and-plugin-examples

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/vision-connector-sdk-and-plugin-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:26:15+00:00

## Project purpose

The Industrial Edge Vision Connector combines industrial cameras with the Industrial Edge ecosystem through an Ethernet interface. It publishes camera data using an integrated ZeroMQ server, enabling high-throughput communication with other applications. Starting with version 1.2.0, the Vision Connector provides feature for importing customer camera connectors into the application for connecting and acquiring images from additional Camera vendors (using camera vendors C++ API) or remote endpoints (such as FTP or cloud storage) which are not supported natively by the Vision Connector. This documentation provides guidance, instructions, and exmaple for creating such custom camera connectors.

## Why this project is used

SDK to Implement custom Industrial camera connectors for usage in Siemens Vision Connector

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, C, C++, CMake, Shell, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/build_drivers.sh, src/build_drivers_with_docker.sh, src/drivers/daheng/build.sh, src/drivers/daheng/include/DxImageProc.h

## Setup and usage

- Installation: To build and prepare your camera connector for use in Vision Connector, we provide utility scripts. The development environment requires Debian 11 (bullseye); if you're using a different operating system, it's strongly recommended to use the Docker container approach instead. For users with Debian 11, the scripts in src/requirements can be used to 
- Installation: Here's the revised section with a note about skipping step 1 when using Docker:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/vision-connector-sdk-and-plugin-examples/blob/main/README.md
- README SHA: 84581456b85f85a5cd7dbe09b75941d28d2441dd
- Manifests: src/CMakeLists.txt, src/Dockerfile, src/template/CMakeLists.txt, src/drivers/daheng/CMakeLists.txt, src/template/tests/CMakeLists.txt, src/drivers/daheng/tests/CMakeLists.txt
- Sampled source files: src/build_drivers.sh, src/build_drivers_with_docker.sh, src/drivers/daheng/build.sh, src/drivers/daheng/include/DxImageProc.h
- Git tree state: captured
- Evidence fingerprint: 65b8f1c928c348379ce4d3a337730ff73d01a362e4004962bd898943b2091ca5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
