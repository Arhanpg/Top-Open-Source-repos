# NVIDIA-ISAAC-ROS/nova_carter

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/nova_carter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:13:58+00:00

## Project purpose

This meta-repository contains the packages required for the Nova Carter robots to control their motors / wheelbase, communicate with the Mission Dispatcher, navigate with Nav2, localize with Isaac ROS Visual SLAM, and reconstruct 3D scenes with Isaac ROS Nvblox.

## Why this project is used

Packages for Nova Carter support

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, CMake, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: isaac_ros_segway_rmp/src/segway_rmp_node.cpp, nova_carter_docking/src/dock_pose_publisher.cpp, isaac_ros_segway_rmp/include/isaac_ros_segway_rmp/segway_rmp_node.hpp, isaac_ros_segway_rmp/launch/isaac_ros_segway_rmp.launch.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/nova_carter/blob/main/README.md
- README SHA: a0dec03b22381143925508bc57b1e883289c806b
- Manifests: isaac_ros_segway_rmp/CMakeLists.txt, nova_carter_bringup/CMakeLists.txt, nova_carter_description/CMakeLists.txt, nova_carter_docking/CMakeLists.txt, nova_carter_navigation/CMakeLists.txt, nova_carter_bringup/test/CMakeLists.txt
- Sampled source files: isaac_ros_segway_rmp/src/segway_rmp_node.cpp, nova_carter_docking/src/dock_pose_publisher.cpp, isaac_ros_segway_rmp/include/isaac_ros_segway_rmp/segway_rmp_node.hpp, isaac_ros_segway_rmp/launch/isaac_ros_segway_rmp.launch.py
- Git tree state: captured
- Evidence fingerprint: 092d493eaea4741f2ee60305e70054a11c568a557df0e760e8e57e864d7afa3d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
