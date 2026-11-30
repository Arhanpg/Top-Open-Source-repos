# Azure/meta-raspberrypi-adu

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/meta-raspberrypi-adu](https://github.com/Azure/meta-raspberrypi-adu)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/meta-raspberrypi-adu/blob/main/README.md)
- README blob SHA: 467671af8792e7bccb7edb603141ffacf364350d
- README bytes captured: 28982
- README truncated at capture limit: False
- Repository ID: 573235483
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T13:06:28+00:00

### Short excerpt (up to 300 words)

> This Yocto meta layer This is a **Yocto ┌──────────────────────────────────────────────────────────────────┐ │ SD Card **Host System**: Ubuntu 20.04+ **Delta Update Requirements**: **RAM**:

### README headings

- meta-raspberrypi-adu
- Quick Start
- Typical build workflow (from parent iot-hub-device-update-yocto repo)
- Ensure all layers are in bblayers.conf, then build:
- Flash to SD card using bmaptool (recommended — faster, verifies integrity)
- Alternative: flash with dd
- sudo dd if=adu-base-image-raspberrypi4-64.wic of=/dev/sdX bs=4M status=progress && sync
- What This Layer Provides
- Requirements
- Hardware Compatibility
- Layer Dependencies
- Documentation
- External Resources
- Overview
- Purpose
- Key Features
- Azure Device Update Agent
- A/B Update System
- Delta Update Support
- Custom SWUpdate
- Boot Health System
- Security and Access Control
- Partition Layout
- Architecture
- Recipe Reference
- recipes-bsp
- `rpi-u-boot-scr` (bbappend)
- `u-boot` (bbappend) + `fw-env-conf`
- recipes-core
- `base-files` (bbappend)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This Yocto meta layer

### Getting started and usage: Quick Start

> This is a **Yocto

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────────────┐ │ SD Card

### Technology and requirements: Requirements

> **Host System**: Ubuntu 20.04+

### Limitations and security: Hardware Compatibility

> **Delta Update Requirements**: **RAM**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 239,340 |
| BitBake | 41,285 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 4
- Forks at capture: 14
- Last updated: 2026-05-22T14:46:46Z
- Last pushed: 2026-06-03T21:04:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/meta-raspberrypi-adu)
- [README](https://github.com/Azure/meta-raspberrypi-adu/blob/main/README.md)
- [Issues](https://github.com/Azure/meta-raspberrypi-adu/issues)
- [Releases](https://github.com/Azure/meta-raspberrypi-adu/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
