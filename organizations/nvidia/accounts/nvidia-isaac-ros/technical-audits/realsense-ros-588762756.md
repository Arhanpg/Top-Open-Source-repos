# NVIDIA-ISAAC-ROS/realsense-ros

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/realsense-ros
- Default branch: ros2-development
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:53:54+00:00

## Project purpose

These are packages for using Intel RealSense cameras (D400 and L500 series, SR300 camera and T265 Tracking Module) with ROS2.

## Why this project is used

Intel(R) RealSense(TM) ROS Wrapper for D400 series, SR300 Camera and T265 Tracking Module

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: realsense2_camera/src/base_realsense_node.cpp, realsense2_camera/src/dynamic_params.cpp, realsense2_camera/src/image_publisher.cpp, realsense2_camera/src/named_filter.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * Node components are currently not supported on RCLPY
- Limitations: * Transformations: /static_tf topic will be disabled
- Limitations: * To get the transformations published:
- Limitations: * Set tf_publish_rate to 1.0 in the launch file (or on the command-line, using -p tf_publish_rate:=1.0)
- Limitations: * Activate and read /tf and /extrinsic/ _to_ topics
- Limitations: * To echo the /extrinsic/ _to_ topic you will need to change the default CLI QoS to match the new QoS that the intra-process flow uses. E.g.:
- Limitations: ros2 topic echo /extrinsics/depth_to_color --qos-durability=volatile --qos-reliability=reliable
- Limitations: * Compressed images using image_transport will be disabled as this isn't supported with intra-process communication

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/realsense-ros/blob/ros2-development/README.md
- README SHA: 3d89df1fed985abc804ae94d8502a571a33f31ec
- Manifests: realsense2_camera/CMakeLists.txt, realsense2_camera_msgs/CMakeLists.txt, realsense2_description/CMakeLists.txt
- Sampled source files: realsense2_camera/src/base_realsense_node.cpp, realsense2_camera/src/dynamic_params.cpp, realsense2_camera/src/image_publisher.cpp, realsense2_camera/src/named_filter.cpp
- Git tree state: captured
- Evidence fingerprint: faa29055403714d58a54a043d549e51c3cfadff980f4f4d5907a36dfac04427f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
