---
repository: google-deepmind/mujoco
url: https://github.com/google-deepmind/mujoco
category: robotics-embedded-iot
subcategory: physics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, CMakeLists.txt, LICENSE and native/Python/Unity/WASM interfaces inspected
---

# google-deepmind/mujoco

**GitHub:** [https://github.com/google-deepmind/mujoco](https://github.com/google-deepmind/mujoco)  
**Category:** Robotics, embedded systems and IoT / physics and robot simulation  
**Default branch:** `main`  
**Audit status:** Manual static review of the physics-engine purpose, native build configuration, language interfaces and Apache-2.0 license. No simulation, model compilation or benchmark was run.

## Technology stack

- **Primary implementation:** C and C++ native physics engine.
- **Build:** CMake; the inspected root build requires CMake 3.16 or later and identifies MuJoCo 4.1.1.
- **Model representation:** XML-based model descriptions compiled into preallocated low-level simulation data structures.
- **Interfaces:** C API, Python bindings and a Unity plug-in are documented by the README.
- **Visualization:** Native desktop visualization and browser/WebAssembly visualization are part of the project ecosystem.
- **License:** Apache-2.0.

## Core features

- Provides a general-purpose physics engine for articulated structures interacting with their environment.
- Targets robotics, biomechanics, graphics/animation and machine-learning research.
- Includes contact dynamics, simulation utilities and a native runtime optimized for preallocated data structures.
- Provides interactive visualization and tools for inspecting models.
- Includes Python tutorials and notebooks for model creation/editing and simulation workflows.
- Supports native and WebAssembly-related build paths.

## Why and how it is useful

MuJoCo is useful for robotics research, model-based control, reinforcement learning, manipulation, locomotion, biomechanics and sim-to-real experimentation. Its XML model format, native engine and Python bindings make it possible to create repeatable simulation experiments and connect them to learning/control pipelines.

## Evidence and verification status

- [Upstream README](https://github.com/google-deepmind/mujoco/blob/main/README.md)
- [Root CMake configuration](https://github.com/google-deepmind/mujoco/blob/main/CMakeLists.txt)
- [LICENSE](https://github.com/google-deepmind/mujoco/blob/main/LICENSE)
- [Official documentation](https://mujoco.readthedocs.io/)
- Verified: engine purpose, C API, Python/Unity interfaces, visualization paths, CMake minimum version, version 4.1.1 and Apache-2.0 license.
- **Version caveat:** The current source CMake file identifies version 4.1.1; select a tagged release intentionally rather than assuming the moving `main` branch is the stable version used by a particular project.
- **Simulation caveat:** Fidelity depends on model geometry, inertial parameters, contact settings, friction and solver configuration. A simulation result is not a physical safety certification.
- Not verified: compilation, contact-solver accuracy, model fidelity, hardware parity, simulation throughput or physical robot behavior.
