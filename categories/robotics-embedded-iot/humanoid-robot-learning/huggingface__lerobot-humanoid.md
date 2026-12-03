---
repository: huggingface/lerobot-humanoid
url: https://github.com/huggingface/lerobot-humanoid
category: robotics-embedded-iot
subcategory: humanoid-robot-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_readme_only
audit_date: 2026-12-04
verification_scope: README, .gitmodules and root file inventory inspected; no root application manifest or LICENSE found
---

# huggingface/lerobot-humanoid

**GitHub:** [https://github.com/huggingface/lerobot-humanoid](https://github.com/huggingface/lerobot-humanoid)  
**Category:** Robotics, embedded systems and IoT / low-cost humanoid robotics workspace  
**Default branch:** main  
**Audit status:** README and submodule-index review only. The repository is a workspace/aggregator of several independent repositories; it has no single root package/build manifest or root LICENSE in the inspected listing.

## Technology stack

- **Project type:** Git submodule workspace connecting humanoid robot design, hardware, model assets, runtime and system identification.
- **Robot/model formats:** URDF and MJCF robot descriptions, STL/mechanical assets and shared Python model helpers are listed in the README.
- **Simulation/learning:** README describes simulation-based system identification, MJWarp replay, CMA-ES parameter fitting and LeRobot policy execution.
- **Runtime scope:** Controllers, calibration, data acquisition, policy execution and deployment across simulation and real hardware.
- **Workspace mechanism:** Git submodules; .gitmodules records five separate component repositories.
- **License:** No root LICENSE was found. Each submodule has its own history, remote and potentially independent license.

## Core features

- Organizes mechanical/control co-design, robot hardware assets, shared robot models, real/simulation runtime and parameter identification in one workspace.
- Provides a design stage for geometry/control assumptions and feasibility experiments.
- Documents a hardware stage with bill of materials, printable parts, wiring and commissioning.
- Separates versioned MJCF/URDF assets and constants from runtime code.
- Connects real-robot logs to simulation parameter fitting through replay and optimization.
- Describes a feedback loop from design and hardware through model, runtime and identification.

## Why and how it is useful

This repository is useful as a navigation point for a reproducible, lower-cost humanoid robotics effort. It helps developers find the correct component repository for design, hardware fabrication, robot models, runtime deployment or sim-to-real parameter identification, rather than treating these concerns as one codebase.

## Evidence and verification status

- [Upstream README](https://github.com/huggingface/lerobot-humanoid/blob/main/README.md)
- [Git submodule map](https://github.com/huggingface/lerobot-humanoid/blob/main/.gitmodules)
- [Repository root](https://github.com/huggingface/lerobot-humanoid/tree/main)
- Verified: five workspace areas and the roles documented in the README; .gitmodules confirms five separate remotes.
- **Repository-map caveat:** The README's repository table names huggingface/lerobot-humanoid-* remotes, but the inspected .gitmodules points to Virgileboat/lerobot-humanoid-* remotes. Confirm the intended canonical upstreams before cloning/updating submodules.
- **License caveat:** No root LICENSE was found and submodules are separate repositories. Review each submodule's own license and notices before copying assets or redistributing a combined build.
- **Maturity/cost caveat:** The README presents a hardware cost target under USD 5,000, not a verified bill of materials or guaranteed procurement cost.
- Not verified: submodule availability, humanoid assembly, calibration, controller behavior, system-identification quality, hardware operation or complete end-to-end reproducibility.
