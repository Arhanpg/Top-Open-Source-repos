# NVIDIA/nautobot-app-nvdatamodels

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nautobot-app-nvdatamodels
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:53:01+00:00

## Project purpose

This app provides the tools necessary to model NVIDIA components in Nautobot.

## Why this project is used

A Nautobot plugin which provides data models for NVIDIA products

## Core features

- NVLinkDomainMembership: NVLinkDomainMembership
  - Evidence: README.md#Features
- ResourceBlock: ResourceBlock
  - Evidence: README.md#Features
- ResourceBlockMembership: ResourceBlockMembership
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, HTML, Jinja, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: griffe, markdown-version-annotations, mkdocs, mkdocs-material, mkdocstrings, mkdocstrings-python, nautobot, pydantic
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/publish-github-release-assets.sh, .github/scripts/validate-release-tag.sh, development/app_config_schema.py, development/nautobot_config.py

## Setup and usage

- Installation: Once the project is mature, installing this app will follow the standard process for installing any Nautobot app:
- Installation: 1. Add nautobot-nvdatamodels to Nautobot's pyproject.toml
- Installation: 1. Add nautobot_nvdatamodels to PLUGINS in nautobot_config.py
- Installation: Currently, there are no plugin configuration options to add to PLUGINS_CONFIG in nautobot_config.py.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nautobot-app-nvdatamodels/blob/dev/README.md
- README SHA: ecef5a0d6fecc311423f7b8078f0e728bc7dee93
- Manifests: pyproject.toml, development/Dockerfile, docs/requirements.txt
- Sampled source files: .github/scripts/publish-github-release-assets.sh, .github/scripts/validate-release-tag.sh, development/app_config_schema.py, development/nautobot_config.py
- Git tree state: captured
- Evidence fingerprint: 3d2c697968ac0cdbf6fa3218afac0f0699ee402cc819498d0047734dd7f192f0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
