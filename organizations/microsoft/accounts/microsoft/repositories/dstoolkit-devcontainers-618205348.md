# microsoft/dstoolkit-devcontainers

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/dstoolkit-devcontainers](https://github.com/microsoft/dstoolkit-devcontainers)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/dstoolkit-devcontainers/blob/main/README.md)
- README blob SHA: e1da991f04dd7dfd3348967e7f4746345dc97a79
- README bytes captured: 24179
- README truncated at capture limit: False
- Repository ID: 618205348
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A machine learning project template that makes it easy to work with multiple Docker based VSCode Dev Containers. Easily transition projects to the cloud and production with automated code quality checks, pytest configuration, CI pipeline templates & AML cloud example

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:38:23+00:00

### Short excerpt (up to 300 words)

> This repository provides a Multiple Dev Container samples This section provides a

### README headings

- Dev Containers for ML feasibility study with VS Code
- Contents
- Introduction and Overview
- Features
- Getting Started
- How to setup dev environment?
- How to create a new directory under src with a new environment
- How to update python packages in the dev container
- Directory Structure
- `notebooks` directory vs `src` directory
- AML Example
- CI Pipeline
- Running all unit tests with `ci-tests.sh`
- How to Configure Azure DevOps CI Pipeline
- Choosing between Azure DevOps Microsoft-hosted vs Self-hosted CI Pipeline
- How to Configure Github Actions CI Pipeline
- Using SSH Keys in Dev Containers
- this part taken from https://code.visualstudio.com/remote/advancedcontainers/sharing-git-credentials
- check that link for the latest version or updates
- ADD SSH Keys to the SSH agent
- if using non-default SSH key, add it to ssh-add command like:
- ssh-add /path/to/your/ssh-key
- Future Roadmap
- Contributing
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction and Overview

> This repository provides a

### Features and capabilities: Features

> Multiple Dev Container samples

### Getting started and usage: Getting Started

> This section provides a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 7,238 |
| Dockerfile | 5,161 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- notebooks/.devcontainer/Dockerfile (capture: captured)
- notebooks/.devcontainer/pyproject.toml (capture: captured) — dependency clues: ipykernel, nbconvert, nbformat
- src/sample_cpu_project/.devcontainer/Dockerfile (capture: captured)
- src/sample_cpu_project/.devcontainer/pyproject.toml (capture: captured)
- src/sample_pytorch_gpu_project/.devcontainer/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 50
- Forks at capture: 15
- Last updated: 2026-12-04T14:53:47Z
- Last pushed: 2026-12-01T23:44:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/dstoolkit-devcontainers)
- [README](https://github.com/microsoft/dstoolkit-devcontainers/blob/main/README.md)
- [Issues](https://github.com/microsoft/dstoolkit-devcontainers/issues)
- [Releases](https://github.com/microsoft/dstoolkit-devcontainers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
