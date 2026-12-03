---
repository: enactic/openarm_mujoco
url: https://github.com/enactic/openarm_mujoco
category: robotics-embedded-iot
subcategory: robotics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml, setup.py, Apache-2.0 LICENSE and model/web asset structure inspected
---

# enactic/openarm_mujoco

**GitHub:** [https://github.com/enactic/openarm_mujoco](https://github.com/enactic/openarm_mujoco)  
**Category:** Robotics, embedded systems and IoT / OpenArm MuJoCo model package  
**Default branch:** `master`  
**Audit status:** Manual static review of the MuJoCo robot descriptions, Python packaging, launch commands and license. No wheel installation, MuJoCo scene or browser simulation was run.

## Technology stack

- **Runtime:** Python 3.10+.
- **Package:** `openarm_mujoco`, version 3.0.0 in the inspected `pyproject.toml`.
- **Simulation:** MuJoCo 3.8.1+ and NumPy.
- **Packaging:** Setuptools; console entry point `openarm-mujoco-launch`.
- **Assets:** MJCF/XML descriptions, STL/OBJ meshes, textures and scenes for OpenArm v2, Cell, v1 and v0.3.
- **Web demo:** README describes a browser simulation using MuJoCo WebAssembly and Three.js.
- **License:** Apache-2.0.

## Core features

- Packages MJCF robot-description assets for multiple OpenArm revisions and configurations.
- Provides a Python install path through pip/uv and an editable development path from source.
- Includes a launch CLI for OpenArm v2 Cell simulation and options for collision walls and alternative model scenes.
- Provides a browser-based simulation interface that can be served locally or viewed through GitHub Pages.
- Includes tests and source modules for packaging/model launch behavior.

## Why and how it is useful

OpenArm MuJoCo is useful for developers who need a ready-to-load simulation model of OpenArm hardware for manipulation, controller development or policy testing. Its package and web demo lower the setup cost for inspecting robot descriptions before connecting to physical hardware.

## Evidence and verification status

- [Upstream README](https://github.com/enactic/openarm_mujoco/blob/master/README.md)
- [Python package metadata](https://github.com/enactic/openarm_mujoco/blob/master/pyproject.toml)
- [Packaging script](https://github.com/enactic/openarm_mujoco/blob/master/setup.py)
- [LICENSE](https://github.com/enactic/openarm_mujoco/blob/master/LICENSE)
- Verified: package version, Python/MuJoCo requirements, launcher entry point, bundled model versions, web simulation description and Apache-2.0 license.
- **Version caveat:** The current package metadata describes version 3.0.0 and MuJoCo 3.8.1+. Use matching model assets and runtime version for reproducible scenes.
- **Simulation caveat:** Robot XML assets are not automatically calibrated to a specific physical OpenArm unit or controller. Verify joint/actuator mappings and physical parameters before using a simulated controller on hardware.
- Not verified: wheel build/install, model loading, collision behavior, browser/WASM compatibility, simulation accuracy or real-arm transfer.
