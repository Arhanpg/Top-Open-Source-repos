# NVIDIA-ISAAC-ROS/ros2_benchmark

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/ros2_benchmark
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:11:57+00:00

## Project purpose

Robots are real-time systems which require complex graphs of heterogeneous computation to perform perception, planning, and control. These graphs of computation need to perform work deterministically and with known latency. The computing platform has a fixed budget for heterogeneous computation (TOPS) and throughput; computation is typically performed on multiple CPUs, GPUs, and additional special purpose, fixed function hardware accelerators.

## Why this project is used

Benchmark the performance of your ROS 2 graphs

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: ros2_benchmark/src/data_loader_node.cpp, ros2_benchmark/src/monitor_node.cpp, ros2_benchmark/src/playback_node.cpp, ros2_benchmark/include/ros2_benchmark/common.hpp

## Setup and usage

- Quickstart: To use and learn to use ros2_benchmark, start by running a sample benchmark. Follow the steps below to start measuring the performance of an AprilTag node with ros2_benchmark.
- Quickstart: 1. Install ROS 2 Humble natively (see here) or launch official Docker container with ROS 2 Humble pre-installed:
- Quickstart: docker run -it ros:humble
- Quickstart: 2. Setup convenience environment variables and install tools.
- Quickstart: export R2B_WS_HOME=~/ros_ws && \
- Quickstart: export ROS2_BENCHMARK_OVERRIDE_ASSETS_ROOT=$R2B_WS_HOME/src/ros2_benchmark/assets && \
- Quickstart: sudo apt-get update && sudo apt-get install -y git git-lfs wget
- Quickstart: 3. Clone this repository along with an available implementation of Apriltag detection and install dependencies.

## Limitations and caveats

- Supported Platforms: This package is designed and tested to be compatible aarch64 and x86_64 platforms using ROS 2 Humble.
- Supported Platforms: | Platform hardware | Platform software | ROS Version |
- Supported Platforms: | ------------------- | --------------------------------------------------- | --------------------------------------------------------- |
- Supported Platforms: | aarch64 x86_64 | Ubuntu 20.04+ | ROS 2 Humble |
- Supported Platforms: > **Note**: ros2_benchmark has been tested on multiple computing platforms including Intel NUC Corei7 11th Gen and Jetson Orin.

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/ros2_benchmark/blob/main/README.md
- README SHA: 2989bc7585fb8f3c7bc3cccd814fb649826d9313
- Manifests: ros2_benchmark/CMakeLists.txt, ros2_benchmark_interfaces/CMakeLists.txt
- Sampled source files: ros2_benchmark/src/data_loader_node.cpp, ros2_benchmark/src/monitor_node.cpp, ros2_benchmark/src/playback_node.cpp, ros2_benchmark/include/ros2_benchmark/common.hpp
- Git tree state: captured
- Evidence fingerprint: dd15580838849673ec7d2dfe8dfa530d0cae464f91be8572c90cb916dd715c7c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
