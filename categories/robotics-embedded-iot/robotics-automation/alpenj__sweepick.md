---
repository: alpenj/sweepick
url: https://github.com/alpenj/sweepick
category: robotics-embedded-iot
subcategory: robotics-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, ARCHITECTURE.md, requirements-mujoco.txt, requirements-cowork.txt and root file inventory inspected; no root LICENSE found
---

# alpenj/sweepick

**GitHub:** [https://github.com/alpenj/sweepick](https://github.com/alpenj/sweepick)  
**Category:** Robotics, embedded systems and IoT / dual-arm mobile manipulation  
**Default branch:** main  
**Audit status:** Manual static review of the robot system README, software architecture, Python requirement lockfiles and repository layout. No simulation, training run or physical robot evaluation was executed.

## Technology stack

- **Robot platform:** TurtleBot3 Waffle mobile base with two SO-101 arms, RGB-D camera and wrist cameras.
- **Middleware/control:** ROS 2, Python research layer and C++ localization/control packages described in ARCHITECTURE.md.
- **Simulation/data:** MuJoCo, RoboTwin, Gymnasium, Isaac Sim references, domain-randomized simulation demonstrations and LeRobot dataset conversion.
- **Learning:** ACT imitation-learning policy; README also describes a custom ACT evaluation pipeline.
- **Manipulation:** MuJoCo Jacobian-based damped least-squares inverse kinematics, trajectory generation and Feetech SO-101 servo integration.
- **Perception/sensing:** RGB-D/depth data, camera-to-base calibration, wrist RGB views and gripper-load-based grasp detection.
- **License:** No root LICENSE file was found in the inspected repository listing.

## Core features

- Coordinates a mobile base and dual arms to pick up small objects from the floor and place them into a target container.
- Provides simulation scenes, expert demonstration collection, dataset conversion, ACT training/evaluation scripts and physical-robot integration notes.
- Uses domain randomization to vary object appearance and scene visual conditions in simulation.
- Defines ROS 2 handoff topics and heartbeat/ready signals between the mobile base and manipulator.
- Uses gripper servo load to detect whether an object was grasped and describes automatic recovery/re-approach after a failed grasp.
- Includes a research/control architecture separating perception and policy work from the real-time control responsibilities.

## Why and how it is useful

SWEEPICK is useful as an end-to-end research example for sim-to-real mobile manipulation: simulation demonstrations, imitation-learning data, dual-arm control and coordination with a mobile base. It can help robotics teams study how a manipulation policy and ROS 2 base/arm handoff fit together in a complete physical-robot task.

## Evidence and verification status

- [Upstream README](https://github.com/alpenj/sweepick/blob/main/README.md)
- [English README](https://github.com/alpenj/sweepick/blob/main/README_EN.md)
- [Architecture document](https://github.com/alpenj/sweepick/blob/main/ARCHITECTURE.md)
- [MuJoCo requirements](https://github.com/alpenj/sweepick/blob/main/requirements-mujoco.txt)
- [Cowork requirements](https://github.com/alpenj/sweepick/blob/main/requirements-cowork.txt)
- Verified: robot hardware components, ROS 2 architecture, simulation/data dependencies, demonstration/evaluation workflow and architecture's separation of research/localization/control layers.
- **Reported-results caveat:** README reports simulated location-completion percentages and a small number of real grasp trials. These are project-maintainer results; this audit did not reproduce them or independently assess statistical reliability.
- **Branch/status caveat:** ARCHITECTURE.md says a reviewed physical-run implementation path was in a work branch and not yet merged into main at the time documented. Do not assume all described real-world execution paths are present in the default branch.
- **License caveat:** No root LICENSE was found in the inspected listing. Confirm licensing and third-party/robot asset terms before copying or redistributing code, datasets, models or media.
- Not verified: simulation results, ACT policy quality, hardware grasp success, safe stopping, mobile-base navigation, ROS 2 interoperability or deployment readiness.
