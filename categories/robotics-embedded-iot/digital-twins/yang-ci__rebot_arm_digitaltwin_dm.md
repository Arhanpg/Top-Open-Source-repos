---
repository: yang-ci/rebot_arm_digitaltwin_dm
url: https://github.com/yang-ci/rebot_arm_digitaltwin_dm
category: robotics-embedded-iot
subcategory: digital-twins
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, requirements.txt, setup.sh, LICENSE and ROS 2/web/MuJoCo architecture inspected
---

# yang-ci/rebot_arm_digitaltwin_dm

**GitHub:** [https://github.com/yang-ci/rebot_arm_digitaltwin_dm](https://github.com/yang-ci/rebot_arm_digitaltwin_dm)  
**Category:** Robotics, embedded systems and IoT / robotic-arm digital twin and control  
**Default branch:** `main`  
**Audit status:** Manual static review of the ROS 2, MuJoCo, physical-arm driver, web console and LLM/MCP control architecture. No installation, simulator run, motor connection or physical robot movement was performed.

## Technology stack

- **Robot/hardware:** reBot Arm B601-DM with Damiao 4340P/4310 motors and USB-CAN interface, as described by the README.
- **Operating systems/ROS:** Ubuntu 22.04 with ROS 2 Humble or Ubuntu 24.04 with ROS 2 Jazzy.
- **Python:** Python 3.10 or 3.12; dependencies include MuJoCo 3.10+, Pinocchio 4.1+, MotorBridge, NumPy, PyYAML and transforms3d.
- **Simulation/control:** MuJoCo dynamics, grasping, real-to-sim synchronization, torque comparison and virtual camera.
- **Middleware/UI:** ROS 2 workspace with multiple packages, rosbridge and a Three.js/HTML/CSS/JavaScript web simulator console.
- **AI integration:** FastMCP and OpenAI Python SDK dependencies are included for LLM/MCP control.
- **License:** CERN Open Hardware Licence Version 2 — Weakly Reciprocal (CERN-OHL-W).

## Core features

- Provides a combined software stack for simulation, control and operation of the reBot Arm B601-DM.
- Includes ROS 2 arm interfaces, real-robot and fake drivers, controller/bringup packages and MuJoCo model assets.
- Supports dynamics/grasping simulation and real2sim synchronization.
- Includes torque comparison, virtual-camera, color-detection and Three.js web-console workflows.
- README describes LLM/MCP-based interaction alongside conventional robot-control interfaces.
- Provides a setup script with check-only mode and compatibility reporting for platform prerequisites.

## Why and how it is useful

This repository is useful as a reference for connecting a physical robotic arm, ROS 2 control packages, a MuJoCo digital twin and a browser-based operator interface. It can help developers study how hardware drivers, simulation, calibration and high-level agent interfaces fit into a single robotics workspace.

## Evidence and verification status

- [Upstream README](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/README.md)
- [Python requirements](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/requirements.txt)
- [Setup script](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/setup.sh)
- [LICENSE](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/LICENSE)
- Verified: documented robot/motor stack, Ubuntu/ROS/Python versions, declared dependencies, ROS 2 package and web console layout, and CERN-OHL-W license.
- **Hardware caveat:** The README specifies a physical arm and USB-CAN device. The repository's presence does not validate motor limits, emergency-stop behavior or safe operation; verify hardware-specific procedures before connecting actuators.
- **License caveat:** CERN-OHL-W is a weakly reciprocal hardware license. Review its source/conveyance terms for the exact design files and software assets you intend to reuse.
- **Security caveat:** The workspace includes LLM/MCP control and physical robot interfaces. Do not expose actuator tools to an untrusted agent without an independent safety layer, bounded commands, operator supervision and hardware interlocks.
- Not verified: setup script execution, ROS build, real/fake driver behavior, simulation fidelity, motor control, torque limits, LLM tool safety or physical robot performance.
