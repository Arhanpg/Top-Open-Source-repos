# NVIDIA/edk2-platforms

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/edk2-platforms
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:06:36+00:00

## Project purpose

This branch holds platforms and drivers actively maintained against the edk2 default branch. If any platform or driver is failing to build against current edk2 and (if applicable) edk2-non-osi, please raise a github issue.

## Why this project is used

NVIDIA fork of tianocore/edk2-platforms

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, DenizenScript, ASL, BitBake, Python, Assembly, NASL, Shell, Makefile, Batchfile, C++, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Platform/AMD/PlatformTools/Server/support/overrides.py, Platform/AMD/PlatformTools/Server/support/postbuild.py, Platform/AMD/PlatformTools/Server/support/prebuild.py, Platform/AMD/PlatformTools/Server/support/prepostbuild_launcher.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Build a platform: The main build process runs in parallel natively. For the toolchain tag, use
- Build a platform: GCC for gcc version 5 or later, GCC4x for earlier versions, or
- Build a platform: CLANGPDB/CLANGDWARF as appropriate when building with clang.
- Build a platform: $ build -a AARCH64 -t GCC -p Platform/ARM/JunoPkg/ArmJuno.dsc
- Build a platform: (Note that the description file gets resolved by the build command through
- Build a platform: searching in all locations specified in **PACKAGES_PATH**.)

## Evidence and provenance

- README: https://github.com/NVIDIA/edk2-platforms/blob/master/Readme.md
- README SHA: 546d9fda219090fd3b941508d7e0941a56716d89
- Manifests: Silicon/Intel/Tools/Makefile, Silicon/Intel/Tools/FitGen/Makefile
- Sampled source files: Platform/AMD/PlatformTools/Server/support/overrides.py, Platform/AMD/PlatformTools/Server/support/postbuild.py, Platform/AMD/PlatformTools/Server/support/prebuild.py, Platform/AMD/PlatformTools/Server/support/prepostbuild_launcher.py
- Git tree state: captured
- Evidence fingerprint: 1394035dd8120e69c878e6f7d47e142dda1f13516142f95464dcd915104d7e3d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
