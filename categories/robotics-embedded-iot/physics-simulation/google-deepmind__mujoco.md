---
repository: google-deepmind/mujoco
url: https://github.com/google-deepmind/mujoco
category: robotics-embedded-iot
subcategory: physics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, CMakeLists.txt, Python pyproject.toml and Apache-2.0 LICENSE inspected
---

# google-deepmind/mujoco

**GitHub:** [https://github.com/google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)  
**Category:** Robotics, embedded systems and IoT / articulated-body physics simulation  
**Default branch:** main  
**Audit status:** Manual static review of the C/C++ simulation engine, CMake build, Python bindings and license. No robot model, simulation or benchmark was executed.

## Technology stack

- **Core engine:** C and C++ physics library for articulated rigid-body dynamics and contact.
- **Build:** CMake 3.16+; the inspected CMake project identifies MuJoCo 4.1.1.
- **Model representation:** XML-based MuJoCo model descriptions compiled into preallocated runtime structures.
- **Interfaces:** C API and official Python bindings; README also links a Unity plug-in and browser/WebAssembly Studio.
- **Python package:** mujoco-core 4.1.1; Python 3.11+ and NumPy are the declared core requirements, with optional rendering/system-identification extras.
- **Visualization:** Native desktop viewer, interactive visualization and browser-based WebAssembly workflows.
- **License:** Apache-2.0.

## Core features

- Simulates articulated structures interacting with environments, including contacts and constraints.
- Exposes fast simulation and physics-related utility functions through a low-level C API.
- Provides a model compiler and preallocated data structures for efficient simulation steps.
- Includes visualization tools, examples, tests and Python tutorials.
- Supports research and development in robotics, biomechanics, graphics/animation and machine learning.
- Provides optional components for rendering, system identification and USD-related workflows.

## Why and how it is useful

MuJoCo is useful for robot dynamics simulation, control algorithm development, policy training/evaluation, biomechanics and physics-based interactive applications. Its performance-oriented runtime and programmatic APIs make it suitable for repeatable simulation environments and reinforcement-learning workflows.

## Evidence and verification status

- [Upstream README](https://github.com/google-deepmind/mujoco/blob/main/README.md)
- [CMake build](https://github.com/google-deepmind/mujoco/blob/main/CMakeLists.txt)
- [Python package metadata](https://github.com/google-deepmind/mujoco/blob/main/python/pyproject.toml)
- [LICENSE](https://github.com/google-deepmind/mujoco/blob/main/LICENSE)
- [Official documentation](https://mujoco.readthedocs.io/)
- Verified: C/C++ engine, MuJoCo version 4.1.1, CMake baseline, Python 3.11+ binding package and Apache-2.0 license.
- **Model caveat:** Simulation fidelity depends on model geometry, inertial parameters, contact settings, solver choices and calibration. An XML model compiling successfully is not proof that it matches a physical robot.
- **Runtime caveat:** Python bindings, optional rendering extras and WebAssembly have distinct platform/runtime constraints. Match the package version and documentation for the desired platform.
- Not verified: numerical fidelity for a robot model, contact accuracy, simulation speed, GPU support, Python binding behavior or policy-transfer quality.
