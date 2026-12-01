# NVIDIA-ISAAC-ROS/mujoco_ros2_control

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/mujoco_ros2_control
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:09:42+00:00

## Project purpose

This repository provides a ros2_control system interface and supporting packages to run ROS 2 controllers against the MuJoCo physics simulator.

## Why this project is used

Provides a ROS 2 control hardware interface for the MuJoCo physics simulator, including plugins for various sensors, RGB-D cameras, and lidar.

## Core features

- Full ros2_control SystemInterface plugin for MuJoCo: Full ros2_control SystemInterface plugin for MuJoCo
  - Evidence: README.md#Key features
- MJCF/URDF conversion utilities to auto-generate MuJoCo models: MJCF/URDF conversion utilities to auto-generate MuJoCo models
  - Evidence: README.md#Key features
- Optional plugin system for extending simulation with custom publishers and services: Optional plugin system for extending simulation with custom publishers and services
  - Evidence: README.md#Key features
- Example demos showing basic control, PID and transmission setups: Example demos showing basic control, PID and transmission setups
  - Evidence: README.md#Key features

## Technology stack

- Languages: C++, Python, CMake, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mujoco_extensions/mujoco_3d_lidar/src/3dlidar.cpp, mujoco_extensions/mujoco_3d_lidar/src/register.cpp, mujoco_ros2_control/src/mujoco_ros2_control_node.cpp, mujoco_ros2_control/src/mujoco_simulation.cpp

## Setup and usage

- Quick start: There are two common ways to get running: build from source (recommended)
- Quick start: or install prebuilt binaries (if available for your distribution).
- Quick start: - Build from source (recommended)
- Quick start: 1. Install required dependencies manually or from rosdep, including the mujoco_vendor package which provides the base MuJoCo install.
- Quick start: 2. Build the workspace (example with a sourced ROS 2 installation):

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/mujoco_ros2_control/blob/main/README.md
- README SHA: 8d0d922875581d4b54c27ce1d55f49d3048948ec
- Manifests: docker/Dockerfile, mujoco_ros2_control/CMakeLists.txt, mujoco_ros2_control_demos/CMakeLists.txt, mujoco_ros2_control_msgs/CMakeLists.txt, mujoco_ros2_control_plugins/CMakeLists.txt, mujoco_ros2_control_tests/CMakeLists.txt
- Sampled source files: mujoco_extensions/mujoco_3d_lidar/src/3dlidar.cpp, mujoco_extensions/mujoco_3d_lidar/src/register.cpp, mujoco_ros2_control/src/mujoco_ros2_control_node.cpp, mujoco_ros2_control/src/mujoco_simulation.cpp
- Git tree state: captured
- Evidence fingerprint: 8db14bd2c965743222715e305249a261cc11b298488d6119491f31065307aca9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
