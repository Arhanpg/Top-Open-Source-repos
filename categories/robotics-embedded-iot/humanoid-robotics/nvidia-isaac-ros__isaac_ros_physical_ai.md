---
repository: NVIDIA-ISAAC-ROS/isaac_ros_physical_ai
url: https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_physical_ai
category: robotics-embedded-iot
subcategory: humanoid-robotics
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P4 / T4 / E3 / Experimental.
---

# NVIDIA-ISAAC-ROS/isaac_ros_physical_ai

**GitHub:** [https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_physical_ai](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_physical_ai)  
**Category:** robotics-embedded-iot / humanoid-robotics  
**Source-report category:** 18. Robotics, Embedded Systems and IoT  
**Stars in report (2026-12-02):** 2  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  
**Discovery track:** Low-star hidden gem.


## What it does

Application-level ROS 2 bringup packages deploying whole-body locomotion (AGILE), bimanual inverse kinematics (cuMotion), XR headset hand/body teleoperation, demonstration recording, LeRobot dataset conversion, and fine- tuned NVIDIA GR00T policy execution on Unitree G1 humanoids across both MuJoCo simulation and real hardware.

## Why it is useful

Freshly published (Nov 2026) Apache-2.0 official NVIDIA reference bridge tying together ROS 2 Lyrical Luth, MuJoCo, LeRobot datasets, and GR00T N foundation policies.

## Core features

Five ROS 2 packages (isaac_ros_data_flywheel, isaac_ros_unitree_g1_cloud_control_bringup, isaac_ros_unitree_g1_gr00t, isaac_ros_unitree_g1_recorder, isaac_ros_unitree_g1_teleop_bringup) supporting the teleop → record → LeRobot → GR00T fine-tune → LEAPP export → deploy loop.

## Technology stack

Python (95.9%), CMake (3.0%), Shell (1.1%), ROS 2 Lyrical Luth, MuJoCo, NVIDIA cuMotion, Isaac Teleop, LeRobot, GR00T/LEAPP.

## Architecture

Modular ROS 2 workspace separating cloud control, XR teleoperation, data flywheel recording, and GR00T inference nodes.

## Installation and quick start

Requires NVIDIA Isaac ROS / ROS 2 Lyrical Luth environment; detailed bringup commands hosted in external Isaac ROS documentation.

## Practical use cases and integration

Humanoid locomotion/manipulation labs deploying Unitree G1 in MuJoCo before sim-to-real transfer.

## Community and trend evidence

Updated Nov 16, 2026 with only 2 stars—a classic Track C early capture ahead of broader robotics adoption.

## License and security

Apache-2.0 (contrast with NVIDIA Isaac Sim's more restrictive Omniverse License Agreement).

## Limitations and risks

Narrow hardware focus (Unitree G1); external Isaac ROS docs returned unavailable in automated extraction; experimental status with minimal community issue history.

## Engineering value score

7.85 / 10 (Usefulness: 8.2 | Popularity: P4 (C:2.5) | Trend: T4 (A:8.8) — U:8.2 P:7.8 I:9.2 Q:8.4 D:8.0 C:2.5 A:8.8 N:9.4 G:8.6 R:9.2).

## Evidence and audit status

Directly browsed GitHub repo (github.com/NVIDIA- ISAAC-ROS/isaac_ros_physical_ai). README, 5 ROS 2 packages, and language breakdown verified; external docs unavailable and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
