# microsoft/Azure_Kinect_ROS_Driver

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Azure_Kinect_ROS_Driver
- Default branch: melodic
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:06:20+00:00

## Project purpose

> NOTE: The Azure Kinect DK has been retired and no longer available. The Azure Kinect DK SDK and ROS Node are no longer maintained.

## Why this project is used

A ROS sensor driver for the Azure Kinect Developer Kit.

## Core features

- A PointCloud2, optionally colored using the color camera: A PointCloud2, optionally colored using the color camera
  - Evidence: README.md#Features
- Raw color, depth and infrared Images, including CameraInfo messages containing calibration information: Raw color, depth and infrared Images, including CameraInfo messages containing calibration information
  - Evidence: README.md#Features
- Rectified depth Images in the color camera resolution: Rectified depth Images in the color camera resolution
  - Evidence: README.md#Features
- Rectified color Images in the depth camera resolution: Rectified color Images in the depth camera resolution
  - Evidence: README.md#Features
- The IMU sensor stream: The IMU sensor stream
  - Evidence: README.md#Features
- A TF2 model representing the extrinsic calibration of the camera: A TF2 model representing the extrinsic calibration of the camera
  - Evidence: README.md#Features
- Microphone array: Microphone array
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/k4a_calibration_transform_data.cpp, src/k4a_ros_bridge_node.cpp, src/k4a_ros_bridge_nodelet.cpp, src/k4a_ros_device.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Reporting Security Issues: Security issues and bugs should be reported privately, via email, to the
- Reporting Security Issues: Microsoft Security Response Center (MSRC) at .
- Reporting Security Issues: You should receive a response within 24 hours. If for some reason you do not, please follow up via
- Reporting Security Issues: email to ensure we received your original message. Further information, including the
- Reporting Security Issues: MSRC PGP key, can be found in the

## Evidence and provenance

- README: https://github.com/microsoft/Azure_Kinect_ROS_Driver/blob/melodic/README.md
- README SHA: 5974d5ac75ed92988b0be3a5302780917bc1ae8b
- Manifests: CMakeLists.txt
- Sampled source files: src/k4a_calibration_transform_data.cpp, src/k4a_ros_bridge_node.cpp, src/k4a_ros_bridge_nodelet.cpp, src/k4a_ros_device.cpp
- Git tree state: captured
- Evidence fingerprint: 0d0adf110412bd1c5244a59c2e6144cec6d7b6dcda523571c60b84cdf26e9221

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
