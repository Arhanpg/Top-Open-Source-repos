# Azure/cyclecloud-healthagent

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/cyclecloud-healthagent](https://github.com/Azure/cyclecloud-healthagent)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/cyclecloud-healthagent/blob/main/README.md)
- README blob SHA: 947f0ee28399348c298c4f48ce0d05a87247d542
- README bytes captured: 31588
- README truncated at capture limit: False
- Repository ID: 972348923
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Healthagent for cyclecloud

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T17:18:19+00:00

### Short excerpt (up to 300 words)

> Healthagent is deployed as **Supported Operating Systems:** Ubuntu

### README headings

- Healthagent
- Table of Contents
- Core Concepts
- Installation
- Requirements
- view the status of healthagent systemd service
- Restart healthagent
- Configuration
- Config File Location
- Default Configuration
- Evaluation Operators
- Override Mechanism
- /etc/healthagent/config.yaml
- Only include keys you want to override.
- Keys set to null are removed from the effective config.
- Ignore the network module. Only load the modules listed.
- CLI Reference
- health -s (Status)
- health -e (Epilog)
- health -p (Prolog)
- health -l (List Checks)
- health -c (Run Specific Checks)
- Run only GpuMemoryCheck during epilog
- Run GpuMemoryCheck on specific GPUs
- Run multiple specific checks
- Run diagnostics with custom test level
- health -C (Show Config)
- health -b (Bash Output)
- Output example:
- gpu,2

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> Healthagent is deployed as

### Technology and requirements: Requirements

> **Supported Operating Systems:** Ubuntu

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 348,795 |
| Shell | 24,059 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: build, cuda-bindings, dbus-next, pydantic, pytest, pytest-asyncio, pyyaml, systemd-python

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 6
- Last updated: 2026-10-16T20:23:30Z
- Last pushed: 2026-10-16T20:24:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/cyclecloud-healthagent)
- [README](https://github.com/Azure/cyclecloud-healthagent/blob/main/README.md)
- [Issues](https://github.com/Azure/cyclecloud-healthagent/issues)
- [Releases](https://github.com/Azure/cyclecloud-healthagent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
