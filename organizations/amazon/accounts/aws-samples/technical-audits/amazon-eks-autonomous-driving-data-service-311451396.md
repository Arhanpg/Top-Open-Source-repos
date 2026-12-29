# aws-samples/amazon-eks-autonomous-driving-data-service

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-autonomous-driving-data-service
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:38:35+00:00

## Project purpose

ADDS is a ROS based data service for replaying selected drive scenes from multimodal driving datasets. The multimodal dataset used with ADDS is typically gathered during the development of advanced driver assistance systems (ADAS), or autonomous driving systems (ADS), and comprises of 2D image, 3D point cloud and vehicle bus data.

## Why this project is used

ADDS is a ROS based data service for replaying selected drive scenes from multimodal driving datasets. The multimodal dataset used with ADDS is typically gathered during the development of advanced driver assistance systems (ADAS), or autonomous driving systems (ADS), and comprises of 2D image, 3D point cloud and vehicle bus data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: a2d2/src/data_client.py, adds/src/a2d2_ros_util.py, adds/src/common/bus_dataset.py, adds/src/common/db_reader.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-autonomous-driving-data-service/blob/master/README.md
- README SHA: f9243bdd2c4fca5bc52929f375efd29745abe28e
- Manifests: adds/catkin_ws/src/CMakeLists.txt, adds/catkin_ws/src/a2d2_msgs/CMakeLists.txt, adds/catkin_ws/src/fordav_msgs/CMakeLists.txt, adds/colcon_ws/src/a2d2_msgs/CMakeLists.txt, adds/colcon_ws/src/fordav_msgs/CMakeLists.txt, scripts/catkin_ws/src/fordav/fordav_pointcloud/CMakeLists.txt
- Sampled source files: a2d2/src/data_client.py, adds/src/a2d2_ros_util.py, adds/src/common/bus_dataset.py, adds/src/common/db_reader.py
- Git tree state: captured
- Evidence fingerprint: ce13f7405bd316a54eb6e43f01978c7815a5b8cc48c289ca9cd72a9adc2a71b5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
