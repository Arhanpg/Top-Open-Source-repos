# NVIDIA/nautobot-app-fsus

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nautobot-app-fsus
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:51:41+00:00

## Project purpose

Field Serviceable Units for Nautobot is an app that adds models for tracking hardware components that may be installed in a Device or kept as spares at a Location. Included are models for CPUs, Disks, Fans, GPUs, GPU Baseboards, HBAs, Mainboards, NICs, PSUs, and RAM Modules, along with generic Other FSUs for tracking types not covered by the specific models. Similar to Devices in Nautobot, an FSU is based on an FSU Type, which is the representation of the physical product - a manufacturer, name, and part number. In addition, FSU Types track common elements of the specific FSU product, for example, a CPU type will have the architecture, clock speed, number of cores, and the PCIe generation.

## Why this project is used

Field Serviceable Units for Nautobot

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: mkdocs, mkdocs-include-markdown-plugin, mkdocs-material, mkdocs-version-annotations, mkdocstrings, mkdocstrings-python, nautobot
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: development/nautobot_config.py, nautobot_fsus/__init__.py, nautobot_fsus/api/__init__.py, nautobot_fsus/api/mixins.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nautobot-app-fsus/blob/dev/README.md
- README SHA: 7e3f5cfc9196f75490bf8444b321e66c30fac997
- Manifests: pyproject.toml, development/Dockerfile, docs/requirements.txt
- Sampled source files: development/nautobot_config.py, nautobot_fsus/__init__.py, nautobot_fsus/api/mixins.py
- Git tree state: captured
- Evidence fingerprint: 1db99c51352e2fd25ddfb200df5d35d0e4afd95f3b324c5e8fa6d7c13761778c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
