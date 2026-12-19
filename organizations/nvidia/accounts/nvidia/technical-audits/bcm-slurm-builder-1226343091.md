# NVIDIA/bcm-slurm-builder

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/bcm-slurm-builder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:49:15+00:00

## Project purpose

> [!IMPORTANT] > As of 06/22/2026 this project has been deprecated.

## Why this project is used

Project to build slurm packages for NVIDIA Base Command Manager

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Makefile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build.sh, pyxis/install-pyxis.sh, slurm_files/power/save_power.py

## Setup and usage

- Usage: Download the project's tarball and expand it somewhere in the cluster's head node.
- Usage: Place yourself inside the directory of the bcm slurm builder project. Then run the script ./build.sh
- Usage: providing the slurm version you would like to build as a parameter. The build process will take care
- Usage: of downloading the slurm source tarball and installing the necessary dependencies to be able to carry out
- Usage: building the packages. When the process is finished, the resulting packages will be in the same directory
- Usage: where ./build.sh was called from.
- Usage: Building on compute nodes is **not** supported at the time.

## Limitations and caveats

- Security: - To make a Vulnerability disclosure, check SECURITY.md.
- Security: - Do not file public issues for security reports.

## Evidence and provenance

- README: https://github.com/NVIDIA/bcm-slurm-builder/blob/main/README.md
- README SHA: 7edec57784828c410c29439618409fded84c298c
- Manifests: none
- Sampled source files: build.sh, pyxis/install-pyxis.sh, slurm_files/power/save_power.py
- Git tree state: captured
- Evidence fingerprint: 6b7e9193016f2ef3a4e957bf83156f58902c1c043095cd4cefbaf54ef2ad6841

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
