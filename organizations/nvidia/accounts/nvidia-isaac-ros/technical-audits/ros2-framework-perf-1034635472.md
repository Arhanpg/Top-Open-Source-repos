# NVIDIA-ISAAC-ROS/ros2_framework_perf

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/ros2_framework_perf
- Default branch: rolling
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:20:15+00:00

## Project purpose

This package provides a benchmarking framework for measuring message processing performance of ROS 2 application graphs. It launches configurable EmitterNode instances within a composable node container to simulate application workloads and measure performance metrics.

## Why this project is used

Measure performance of message flows through ROS 2

## Core features

- Launches multiple EmitterNode instances based on YAML configuration: Launches multiple EmitterNode instances based on YAML configuration
  - Evidence: README.md#Key Features
- Manages node lifecycle transitions (configure, activate, deactivate, shutdown): Manages node lifecycle transitions (configure, activate, deactivate, shutdown)
  - Evidence: README.md#Key Features
- Collects message publishing/receiving data with timestamps: Collects message publishing/receiving data with timestamps
  - Evidence: README.md#Key Features
- Monitors system resource usage (CPU, memory, page faults, context switches): Monitors system resource usage (CPU, memory, page faults, context switches)
  - Evidence: README.md#Key Features
- Supports perf profiling for detailed performance analysis: Supports perf profiling for detailed performance analysis
  - Evidence: README.md#Key Features
- Generates JSON reports with raw message data: Generates JSON reports with raw message data
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, C++, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ros2_framework_perf/src/emitter_node.cpp, ros2_framework_perf/include/ros2_framework_perf/emitter_node.hpp, ros2_framework_perf/launch/emitter.launch.py, ros2_framework_perf/ros2_framework_perf/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/ros2_framework_perf/blob/rolling/README.md
- README SHA: 55c1571c513512bcb2f89e5d3610fdd552364c12
- Manifests: ros2_framework_perf/CMakeLists.txt, ros2_framework_perf_interfaces/CMakeLists.txt
- Sampled source files: ros2_framework_perf/src/emitter_node.cpp, ros2_framework_perf/include/ros2_framework_perf/emitter_node.hpp, ros2_framework_perf/launch/emitter.launch.py, ros2_framework_perf/ros2_framework_perf/__init__.py
- Git tree state: captured
- Evidence fingerprint: 57f2699a3469f3d853ac91edb63aeee82200a6ab9977ec8d6b5a22ade98411de

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
