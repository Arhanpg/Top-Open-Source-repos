# awslabs/aws-ros-client-library-microcontrollers

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-ros-client-library-microcontrollers
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:01:16+00:00

## Project purpose

This is a ROS2 client for micro controllers. It strives to provide the same programming paradigms offered by the ROS RCL interface while also taking into account the limitations on resource constrained devices. It is meant to be a generic interface that can have the DDS/DDS-XRCE implementation swapped out underneath.

## Why this project is used

A ROS Client Library targeted at microcontrollers that will connect to the ROS network using DDS-XRCE.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: rcluc/src/rcluc/rcluc.c, rcluc/src/rcluc/rmwu_micrortps.c, rcluc/include/rcluc/rcluc.h, rcluc/include/rcluc/rcluc_default_configs.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-ros-client-library-microcontrollers/blob/master/README.md
- README SHA: 6974da10ed0d32671a9d0c8caca89e3c9da76869
- Manifests: rcluc/CMakeLists.txt, rcluc/src/CMakeLists.txt, rcluc/src/examples/CMakeLists.txt, rcluc/src/rcluc/CMakeLists.txt, rcluc/src/examples/HelloWorldMessage/CMakeLists.txt, rcluc/src/examples/HelloWorldPublisher/CMakeLists.txt
- Sampled source files: rcluc/src/rcluc/rcluc.c, rcluc/src/rcluc/rmwu_micrortps.c, rcluc/include/rcluc/rcluc.h, rcluc/include/rcluc/rcluc_default_configs.h
- Git tree state: captured
- Evidence fingerprint: 90a583a1dc1eb0811d1a2683105ee3f7c13926f4f752ac9e1e1e94c25f158d64

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
