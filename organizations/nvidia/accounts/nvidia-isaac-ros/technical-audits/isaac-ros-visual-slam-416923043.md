# NVIDIA-ISAAC-ROS/isaac_ros_visual_slam

- Company/account: NVIDIA / NVIDIA-ISAAC-ROS (official-project-linked account)
- Repository: https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam
- Branch: main; repository ID: 416923043
- Current upstream head inspected: `c7c42a02d4c870e4e0621ea486d4fda564881142` (2026-11-18)
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Scope: README, root licence, ROS package manifest, Visual SLAM node, launch file and map service definitions.
- Confidence: medium; static ROS 2 source and interface review.

## Purpose and architecture

Isaac ROS Visual SLAM is a GPU-accelerated ROS 2 package for visual-inertial odometry and mapping. Its README describes one or more stereo-camera streams and optional IMU data, keypoint tracking, loop closure and odometry output for mobile robots and drones. The inspected package manifest reports version 5.1.0 and declares ROS 2, CUDA-buffer, image-processing, TensorRT and Foxglove-related package dependencies.

The launch file composes the `VisualSlamNode` component in a ROS 2 component container. The node subscribes to camera image topics, optional segmentation-mask topics and other sensor inputs; it publishes SLAM/odometry and visualization data and registers services for reset, pose retrieval, pose update and map lifecycle operations.

## Trust boundary: map-file services

The node exposes `visual_slam/save_map`, `visual_slam/load_map` and `visual_slam/localize_in_map`. The `FilePath` service interface accepts a caller-supplied string `file_path`; the localize service accepts a `map_folder_path` and pose hint.

In the inspected callbacks:
- Save-map passes the supplied path to `impl_->SaveMap`.
- Load-map copies the supplied path into `load_map_folder_path_` and reports success.
- Localize-in-map can replace that stored path from the request before starting asynchronous localization.

The reviewed node code does not show an application-level path allowlist or per-caller authorization check on these callbacks. That is a deployment trust-boundary observation, not proof of a remotely exploitable path traversal or file-write vulnerability: the effective exposure depends on ROS 2/DDS discovery, domain configuration, enabled DDS-Security policies, network reachability and the underlying map I/O implementation.

For production robots, isolate the ROS domain/network, enable DDS-Security where supported, restrict which nodes may call map services, and use filesystem permissions or an application-level allowed-map directory. Avoid exposing map-management services to arbitrary ROS participants.

## Runtime and sensor considerations

Camera topics, IMU timing, calibration files, coordinate frames and map directories are deployment inputs that materially affect SLAM reliability. Keep sensor calibration and saved maps protected, and validate the supported camera/JetPack/CUDA/ROS release matrix before deployment. README benchmark figures are upstream claims and were not reproduced in this review.

## Licence and verification boundary

The repository root and ROS package manifest declare Apache-2.0. Package tests and MCAP/rosbag test fixtures are present, including service tests for saving/loading maps and localization, but were not executed.

No ROS build, launch, camera/IMU hardware test, ROS graph security test, map-service test, map-path adversarial test, accuracy benchmark or vulnerability scan was run.

## Evidence

- [README and architecture overview](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/README.md)
- [Apache-2.0 licence](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/LICENSE)
- [ROS package manifest and version](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/isaac_ros_cuvslam/package.xml)
- [Visual SLAM node and services](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/isaac_ros_cuvslam/src/visual_slam_node.cpp)
- [ROS 2 component launch file](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/isaac_ros_cuvslam/launch/isaac_ros_visual_slam.launch.py)
- [FilePath service interface](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/isaac_ros_visual_slam_interfaces/srv/FilePath.srv)
- [LocalizeInMap service interface](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_visual_slam/blob/main/isaac_ros_visual_slam_interfaces/srv/LocalizeInMap.srv)

Static README, licence, package manifest, selected node and interface review only; no ROS/GPU runtime verification.
