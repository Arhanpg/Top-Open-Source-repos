# Azure/meta-azure-device-update-samples

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/meta-azure-device-update-samples](https://github.com/Azure/meta-azure-device-update-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/meta-azure-device-update-samples/blob/main/README.md)
- README blob SHA: f3503ee26a0be4ac28b16bfc2cde5a55fb31fb88
- README bytes captured: 48503
- README truncated at capture limit: False
- Repository ID: 1132463241
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Board-agnostic Yocto layer for Azure Device Update demos: delta generation, versioned sample images, and ADU feature testing independent of hardware platforms.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T13:03:16+00:00

### Short excerpt (up to 300 words)

> This layer provides a WITH_FEATURE_DELTA_UPDATE ??= "1" **To %%{init: {'theme': 'base', 'themeVariables': **Required BitBake Variables** (set

### README headings

- meta-azure-device-update-samples
- Table of Contents
- Why Use This Layer for Delta Updates?
- Key Benefits
- Who Should Use This Layer?
- What You Get
- Important Notice
- Purpose
- What This Layer Demonstrates
- What This Layer Does NOT Provide
- Architecture Overview
- Quick Start
- Prerequisites
- REQUIRED: RSA signing keys for SWUpdate package verification
- OPTIONAL: ADU manifest metadata (defaults shown)
- 1. Add Layer to Your Build
- Add required dependencies first
- Add samples layer
- 2. Build Sample Update Images
- Build all three versioned sample images (v1.0.0, v2.0.0, v3.0.0)
- Or use the convenience script (if using iot-hub-device-update-yocto repo)
- 3. Generate Delta Files
- Generate all delta files with automatic verification
- Recipes Provided
- Sample Image Recipes
- Delta Generation Recipe
- Delta generation tasks run SERIALLY to prevent file conflicts
- when multiple tasks access the same source file (e.g., v1)
- v1→v3 runs AFTER v1→v2 completes (both access v1 source)
- v2→v3 runs LAST (after both v1-based deltas complete)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Purpose

> This layer provides a

### Features and capabilities: Enable delta update feature by default

> WITH_FEATURE_DELTA_UPDATE ??= "1" **To

### Architecture and design: Architecture Overview

> %%{init: {'theme': 'base', 'themeVariables':

### Technology and requirements: Prerequisites

> **Required BitBake Variables** (set

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| BitBake | 89,030 |
| Shell | 16,606 |
| Python | 13,518 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-05-22T14:46:07Z
- Last pushed: 2026-05-22T14:45:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/meta-azure-device-update-samples)
- [README](https://github.com/Azure/meta-azure-device-update-samples/blob/main/README.md)
- [Issues](https://github.com/Azure/meta-azure-device-update-samples/issues)
- [Releases](https://github.com/Azure/meta-azure-device-update-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
