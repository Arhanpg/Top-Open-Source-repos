---
repository: yang-ci/rebot_arm_digitaltwin_dm
url: https://github.com/yang-ci/rebot_arm_digitaltwin_dm
category: robotics-embedded-iot
subcategory: digital-twins
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, PROJECT_ARCHITECTURE_ZH.md, requirements.txt and CERN-OHL-W LICENSE inspected
---

# yang-ci/rebot_arm_digitaltwin_dm

**GitHub:** [https://github.com/yang-ci/rebot_arm_digitaltwin_dm](https://github.com/yang-ci/rebot_arm_digitaltwin_dm)  
**Category:** Robotics, embedded systems and IoT / ROS 2 and MuJoCo digital twin  
**Default branch:** main  
**Audit status:** Manual static review of the ROS 2 workspace, MuJoCo dependency set, hardware interface and browser console architecture. No robot, motor bus, simulation or LLM control session was run.

## Technology stack

- **Robot/software target:** reBot Arm B601-DM, a six-degree-of-freedom arm with gripper and Damiao motor drivers.
- **Middleware:** ROS 2 Jazzy on Ubuntu 24.04/Python 3.12 or ROS 2 Humble on Ubuntu 22.04/Python 3.10.
- **Simulation/kinematics:** MuJoCo 3.10+, Pinocchio 4.1+, ROS 2 robot-description packages, URDF/STL assets and model XML.
- **Hardware interface:** MotorBridge 0.5+ over USB-CAN for the Damiao actuators.
- **Web console:** Node.js 18+ and Three.js/HTML/CSS/JavaScript, connected to ROS via rosbridge.
- **Agent integration:** FastMCP and OpenAI package dependencies for natural-language control and MCP tools.
- **Other Python dependencies:** NumPy, PyYAML, transforms3d, Tornado and psutil.
- **License:** Root LICENSE declares CERN Open Hardware Licence v2 – Weakly Reciprocal (CERN-OHL-W); check file-level notices and the covered-source definition before reusing individual code/assets.

## Core features

- Provides ROS 2 interfaces for the arm, including messages, services, actions, controller and bring-up packages.
- Includes real-hardware and Fake Driver modes with a shared ROS interface.
- Provides MuJoCo simulation for kinematics, dynamics, contact/grasping and virtual camera workflows.
- Describes real-to-simulation synchronization, torque comparison and color-detection workflows.
- Includes a browser console for visualization, ROS control, camera preview and LLM-based interactions.
- Exposes ROS capabilities through an agent/MCP interface rather than coupling the browser directly to the motor driver.

## Why and how it is useful

This project is useful as a hardware-specific digital-twin and teaching stack for the B601-DM arm. It connects the robot's real ROS 2 interface to a MuJoCo simulation and browser-based control surface, allowing developers to explore arm control, grasping and perception workflows before connecting to physical motors.

## Evidence and verification status

- [Upstream README](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/README.md)
- [Architecture and component map](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/PROJECT_ARCHITECTURE_ZH.md)
- [Python requirements](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/requirements.txt)
- [LICENSE](https://github.com/yang-ci/rebot_arm_digitaltwin_dm/blob/main/LICENSE)
- Verified: target robot, ROS 2/Ubuntu/Python combinations, dependencies, five ROS packages described in the architecture document, browser-console role and declared CERN-OHL-W license.
- **Hardware caveat:** The dependency and control stack is tailored to the named B601-DM/Damiao actuator configuration. Do not assume it works unchanged with other arms or motor buses.
- **License caveat:** CERN-OHL-W is a hardware-oriented weakly reciprocal license. Review exactly which source/design files are marked as covered source; do not assume the root notice makes every third-party dependency or external SDK part of the same license.
- **Safety caveat:** Real motor control, gravity compensation and motion commands require physical limits, emergency stop, enable-state checks and safe test procedures. Static inspection does not establish safety certification.
- Not verified: installation, motor communication, real-time control stability, collision handling, simulation fidelity, browser/agent integration or physical robot operation.
