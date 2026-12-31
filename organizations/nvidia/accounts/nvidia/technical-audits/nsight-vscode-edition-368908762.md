# NVIDIA/nsight-vscode-edition

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nsight-vscode-edition
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:24:55+00:00

## Project purpose

Nsight Visual Studio Code edition is an extension for Visual Studio Code that provides support for CUDA development, including features such as Intellisense, debugging, debugger views, and productivity enhancements.

## Why this project is used

A Visual Studio Code extension for building and debugging CUDA applications.

## Core features

- **CUDA C++ Language Support**: **CUDA C++ Language Support**
  - Evidence: README.md#Key Features
- **CUDA Kernel Breakpoint Support and Kernel Execution Control**: **CUDA Kernel Breakpoint Support and Kernel Execution Control**
  - Evidence: README.md#Key Features
- **GPU and Kernel State Inspection**: **GPU and Kernel State Inspection**
  - Evidence: README.md#Key Features

## Technology stack

- Languages: TypeScript, Cuda, C++, CSS, JavaScript, Makefile, CMake, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/autoStartTaskProvider.ts, src/debugAdapterTracker.ts, src/debugController.ts, src/debugger/cudaBuiltins.ts

## Setup and usage

- Quick Start: **Open or create a new CUDA application.**
- Quick Start: **Configure CUDA C++ editing support**
- Quick Start: Open a workspace that contains .cu or .cuh files. Nsight can automatically
- Quick Start: prompt to configure CUDA C++ language support, or you can run **CUDA: Configure
- Quick Start: CUDA C++ Language Support** from the Command Palette.
- Quick Start: For clangd, Nsight can generate a project-owned .clangd file and will not
- Quick Start: overwrite an existing one. If a .clangd file already exists, run **CUDA:
- Quick Start: Generate .clangd** and confirm the prompt to create a .clangd.nsight.example

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nsight-vscode-edition/blob/master/README.md
- README SHA: 5215b2cff94a5245c2a552eac662e06f25df424a
- Manifests: package.json, test/projects/CMakeLists.txt, src/test/testPrograms/Makefile, test/projects/default/CMakeLists.txt, test/projects/driverApis/CMakeLists.txt, src/test/testPrograms/concurrent/Makefile
- Sampled source files: src/autoStartTaskProvider.ts, src/debugAdapterTracker.ts, src/debugController.ts, src/debugger/cudaBuiltins.ts
- Git tree state: captured
- Evidence fingerprint: 6a8a95f25faf8eebe6ce4a67c39c19321f151fee7df26d1645afbad963a42f0e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
