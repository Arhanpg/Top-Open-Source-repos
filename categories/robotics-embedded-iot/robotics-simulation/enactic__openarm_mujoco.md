---
repository: enactic/openarm_mujoco
url: https://github.com/enactic/openarm_mujoco
category: robotics-embedded-iot
subcategory: robotics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml, launcher source and Apache-2.0 LICENSE inspected
---

# enactic/openarm_mujoco

**GitHub:** [https://github.com/enactic/openarm_mujoco](https://github.com/enactic/openarm_mujoco)  
**Category:** Robotics, embedded systems and IoT / OpenArm MuJoCo model assets  
**Default branch:** master  
**Audit status:** Manual static review of the MJCF asset library, Python package manifest, simulator launcher and license. No OpenArm model was loaded or simulated.

## Technology stack

- **Language/runtime:** Python 3.10+ package with MuJoCo 3.8.1+ and NumPy.
- **Package:** openarm_mujoco, version 3.0.0 in the inspected pyproject.toml.
- **Build/distribution:** Setuptools and wheel; command-line entry point for launching the simulator.
- **Robot models:** MJCF assets for OpenArm v2, OpenArm Cell, v1 and v0.3.
- **Visualization:** MuJoCo viewer and a browser-based MuJoCo Web experience using MuJoCo WebAssembly and Three.js.
- **License:** Apache-2.0.

## Core features

- Provides maintained MuJoCo description files for multiple OpenArm hardware variants.
- Includes launch scripts for the default OpenArm Cell model and older bimanual models.
- Allows selection of a named keyframe, static inspection mode, collision-wall option and optional visualization sheet.
- Provides a browser-based interface for manipulating arm models with keyboard controls and sliders.
- Is packaged as a Python dependency so other projects can import the MJCF assets or launch scripts.

## Why and how it is useful

OpenArm MuJoCo is useful for robotics developers who need a ready-to-use physics model of OpenArm hardware in MuJoCo. It can support kinematics/control experiments, simulation visualization and integration into larger robotics learning pipelines without each user rebuilding the robot model from scratch.

## Evidence and verification status

- [Upstream README](https://github.com/enactic/openarm_mujoco/blob/master/README.md)
- [Python package manifest](https://github.com/enactic/openarm_mujoco/blob/master/pyproject.toml)
- [Simulator launcher source](https://github.com/enactic/openarm_mujoco/blob/master/src/openarm_mujoco/v2/launch.py)
- [LICENSE](https://github.com/enactic/openarm_mujoco/blob/master/LICENSE)
- [Browser simulator guide](https://github.com/enactic/openarm_mujoco/blob/master/web/README.md)
- Verified: package/version, Python/MuJoCo requirements, model variants, CLI entry point, viewer options and Apache-2.0 license.
- **Model caveat:** Simulation quality depends on the MJCF geometry, masses, inertias, joint limits and actuator parameters matching the corresponding physical OpenArm revision. Validate the model against the exact hardware version.
- **Compatibility caveat:** The inspected package requires Python 3.10+ and MuJoCo 3.8.1+. Browser WASM visualization has a separate runtime path from native MuJoCo.
- Not verified: model accuracy, collision fidelity, actuator dynamics, sim-to-real performance, browser behavior or compatibility with a particular OpenArm build.
