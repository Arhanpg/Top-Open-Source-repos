---
repository: huggingface/lerobot-humanoid
url: https://github.com/huggingface/lerobot-humanoid
category: robotics-embedded-iot
subcategory: humanoid-robot-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README and .gitmodules inspected; root contains a submodule workspace rather than a unified application, and no root LICENSE/build manifest was found
---

# huggingface/lerobot-humanoid

**GitHub:** [https://github.com/huggingface/lerobot-humanoid](https://github.com/huggingface/lerobot-humanoid)  
**Category:** Robotics, embedded systems and IoT / humanoid robot learning workspace  
**Default branch:** `main`  
**Audit status:** README/submodule-inventory review. The root repository is a workspace that links five separate Git repositories; those subprojects were not individually audited as part of this dossier.

## Technology stack

- **Project type:** Multi-repository humanoid robotics workspace rather than one integrated source package.
- **Submodules:** Design, hardware, model, runtime and system-identification repositories are listed by the README and configured in `.gitmodules`.
- **Robot description:** MJCF/URDF model assets and shared constants.
- **Simulation/identification:** README describes simulation-based parameter identification using MJWarp replay and CMA-ES.
- **Learning/runtime:** LeRobot integration, calibration, policy execution and real-robot/simulation runtime are described at the workspace level.
- **License/build:** No root LICENSE or unified build/dependency manifest was found in the inspected listing; each submodule may have its own license and build instructions.

## Core features

- Groups mechanical/control co-design, printable hardware assets, robot models, runtime deployment and simulation-based identification.
- Defines design and feasibility work before hardware choices.
- Organizes BOM, STL exports, wiring and commissioning documentation in a hardware subproject.
- Separates shared MJCF/URDF robot assets from real-robot/simulation runtime.
- Includes a parameter-identification subproject intended to fit simulation parameters from real data.
- README gives a hardware cost target below USD 5,000, dependent on component sourcing, shipping and taxes; this is a target, not a verified bill of materials total.

## Why and how it is useful

LeRobot Humanoid Workspace is useful as a navigation point for studying a reproducible humanoid-robot development workflow from mechanical design through hardware, robot descriptions, runtime and system identification. Its submodule architecture keeps specialist components separate, but users need to clone/update the submodules and follow the instructions of each individual project.

## Evidence and verification status

- [Upstream README](https://github.com/huggingface/lerobot-humanoid/blob/main/README.md)
- [.gitmodules](https://github.com/huggingface/lerobot-humanoid/blob/main/.gitmodules)
- [Workspace tree](https://github.com/huggingface/lerobot-humanoid/tree/main)
- Verified: five subproject roles, submodule paths/remotes, workflow description and hardware cost target as stated by the README.
- **Source boundary:** The root repository is an aggregator; it does not itself contain one unified humanoid application source tree. The nested repositories have their own code, histories, remotes and licenses.
- **License caveat:** No root license was found. Check each submodule's LICENSE and terms before reusing hardware designs, robot assets or source code.
- **Completeness caveat:** The README names Hugging Face project paths while `.gitmodules` currently records GitHub remotes under the Virgileboat account. Follow the actual submodule configuration when initializing the workspace.
- Not verified: cloning all submodules, BOM cost, robot fabrication, calibration, policy execution, simulation identification or physical robot performance.
