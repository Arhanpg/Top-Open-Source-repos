# NVIDIA/nvidia-vera-kist

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-vera-kist
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:42:32+00:00

## Project purpose

nvidia-vera-kist is a daemon that orchestrates CPU IST (In-System Test). It manages the full IST lifecycle — verifying test vector collateral, running signature checks, coordinating host power-cycle sequences, launching the kist_itm test runner, and archiving results. It also handles test vector firmware updates by accepting PLDM-wrapped images and managing mount/activation state.

## Why this project is used

Nvidia Vera KIST

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Shell, Meson, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dbus_state_publisher.cpp, src/hook_runner.cpp, src/host_power_monitor.cpp, src/ist_app.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Adding a platform: platform_cfg.json is the same on every board; tegra MODS in the factory also
- Adding a platform: reads its storage paths. The board's facts come from entity-manager records
- Adding a platform: (schema nvidia_ist.json in entity-manager), which the daemon and the hooks
- Adding a platform: The platform name prefix (HGX_ on the HMC, none on a BMC) comes from the name
- Adding a platform: of the CPU NvDevice records (HGX_CPU_ , CPU_ ). The vector inventory
- Adding a platform: object is /xyz/openbmc_project/inventory_software/ IST_Vectors, and the
- Adding a platform: CAK bypass (ist_cak_bypass.sh, run after the power cycle; the run fails if it
- Adding a platform: is missing) goes to /xyz/openbmc_project/DOT/ IRoT_CPU_ . The bypass

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-vera-kist/blob/develop/README.md
- README SHA: 8ac5afd2513c9b69521685aa0f35f2932f364522
- Manifests: Dockerfile
- Sampled source files: src/dbus_state_publisher.cpp, src/hook_runner.cpp, src/host_power_monitor.cpp, src/ist_app.cpp
- Git tree state: captured
- Evidence fingerprint: fc7b4395411b27deb219f81ff90f371c9027dfde349695de63835c50f9b039a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
