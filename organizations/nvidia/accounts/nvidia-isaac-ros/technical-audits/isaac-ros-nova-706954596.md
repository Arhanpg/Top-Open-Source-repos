# NVIDIA-ISAAC-ROS/isaac_ros_nova

- Company: NVIDIA
- Account: NVIDIA-ISAAC-ROS
- Repository: https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nova
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:13:46+00:00

## Project purpose

Optimized Isaac ROS packages for Isaac Nova Orin.

## Why this project is used

ROS 2 support packages for Nova.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: matplotlib, numpy, pandas, rosbags
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: isaac_ros_correlated_timestamp_driver/src/correlated_timestamp_driver_node.cpp, isaac_ros_data_recorder/src/event_recorder_node.py, isaac_ros_data_recorder/src/rosbag2_node.py, isaac_ros_data_replayer/src/compressed_image_to_compressed_video_node.cpp

## Setup and usage

- Quickstart: It is recommended to use Nova through the Isaac ROS Nova meta-package. This package will launch all the sensor drivers for your defined Nova system. Guidelines and instructions on its use can be found here.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nova/blob/main/README.md
- README SHA: b7b581da182e36d720a1fd27cd494e507fd7b862
- Manifests: hawk_description/CMakeLists.txt, isaac_ros_correlated_timestamp_driver/CMakeLists.txt, isaac_ros_data_recorder/CMakeLists.txt, isaac_ros_data_replayer/CMakeLists.txt, isaac_ros_data_validation/requirements.txt, isaac_ros_data_validation/setup.py
- Sampled source files: isaac_ros_correlated_timestamp_driver/src/correlated_timestamp_driver_node.cpp, isaac_ros_data_recorder/src/event_recorder_node.py, isaac_ros_data_recorder/src/rosbag2_node.py, isaac_ros_data_replayer/src/compressed_image_to_compressed_video_node.cpp
- Git tree state: captured
- Evidence fingerprint: 2e764efdd3ca56470fb8671c74b6daf6ecb656f9fd361d69033ea05139c0a21c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
