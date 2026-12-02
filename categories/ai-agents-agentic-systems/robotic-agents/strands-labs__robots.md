---
repository: strands-labs/robots
url: https://github.com/strands-labs/robots
category: ai-agents-agentic-systems
subcategory: robotic-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, package layout and LICENSE inspected
---

# strands-labs/robots

**GitHub:** [https://github.com/strands-labs/robots](https://github.com/strands-labs/robots)  
**Category:** AI agents and agentic systems / robotics  
**Default branch:** `main`  
**Audit status:** Manual static review of the robot/simulation/policy abstractions, optional dependency groups and license. No simulated or physical robot was controlled.

## Technology stack

- **Language/runtime:** Python 3.10+; README setup example uses Python 3.12.
- **Core package:** `strands-robots`, with NumPy and robot-description resources as base dependencies.
- **Simulation backends:** MuJoCo on CPU; NVIDIA Isaac Sim and Newton GPU-oriented simulation paths through optional extras.
- **Robot hardware / interfaces:** SO-100/SO-101 arms, Unitree robots and ROS 2 integrations are documented; physical device drivers and ROS packages are installed separately.
- **Policies:** Python callables, ONNX policies, LeRobot checkpoints and local/remote policy sources.
- **Agent integration:** Optional Strands Agents tools, exposing robot, simulation and mesh capabilities as agent tools.
- **Recording / networking / UI:** LeRobot v3 datasets, Zenoh mesh, AWS IoT Core, FastAPI/Uvicorn/WebSockets dashboard and browser-based visualization are optional extras.
- **License:** Apache-2.0.

## Core features

- Uses three central abstractions: `Simulation` (world), `Robot` (body in a simulated or real world) and `Policy` (maps observations to actions).
- A single robot interface can run in simulation or connect to a real robot.
- Includes descriptions/registry for 76 named robots plus support for custom MJCF or URDF models.
- Supports robot policies from Python functions, ONNX models and LeRobot checkpoints.
- Records robot activity into LeRobot v3 datasets.
- Adds ROS 2 control paths, mesh communication over Zenoh or AWS IoT Core, and agent tools for Strands workflows.
- Provides a dashboard with 3D view, controls, cameras, chat, voice and emergency-stop controls.
- README describes a safety manifest, a safety chain and an e-stop for each robot.

## Why and how it is useful

Strands Robots is useful for prototyping embodied-agent workflows with a common interface across simulation and physical robotics. It lets developers use the same policy code in a simulated environment and on supported hardware, then expose observations/actions to Strands agents while retaining a safety-checking layer. It is a robotics integration library, not a general-purpose autonomous robot model.

## Evidence and verification status

- [Upstream README](https://github.com/strands-labs/robots/blob/main/README.md)
- [Package metadata and optional extras](https://github.com/strands-labs/robots/blob/main/pyproject.toml)
- [LICENSE](https://github.com/strands-labs/robots/blob/main/LICENSE)
- Verified: Python version, core dependencies, simulation backends, hardware/policy integrations, robot count claim, Strands tool extras and Apache-2.0 license.
- **Hardware safety caveat:** Real robot control requires the correct drivers, calibration, limits and operator safety procedures. The README mentions a safety chain and e-stop, but this audit did not test them or certify any hardware configuration.
- **Resource caveat:** Isaac Sim, Newton, LeRobot, GPU simulation and cloud/IoT mesh support are optional extras with substantial platform-specific requirements; a base install does not include every backend.
- Not verified: simulation fidelity, robot compatibility, physical safety, e-stop behavior, policy quality, performance or hardware operation.
