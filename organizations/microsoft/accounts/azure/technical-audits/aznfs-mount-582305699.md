# Azure/AZNFS-mount

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AZNFS-mount
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T03:58:52+00:00

## Project purpose

The mount helper discussed here is designed to work seamlessly with both NFSv3 and NFSv4 protocols. Its functionality spans across use cases that ensure robust handling of endpoint IP address changes for Azure Blob NFSv3 mounts and provision of a secure communication channel for Azure File NFSv4 mounts:

## Why this project is used

The mount helper discussed here is designed to work seamlessly with both NFSv3 and NFSv4 protocols. Its functionality spans across use cases that ensure robust handling of endpoint IP address changes for Azure Blob NFSv3 mounts and provision of a secure communication channel for Azure File NFSv4 mounts:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Shell, C, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: turbonfs/src/main.cpp, lib/common.sh, src/mount.aznfs.c, src/mountscript.sh

## Setup and usage

- Non-Interactive Installation: - Installation and upgrades do not prompt, so no extra setup is needed for a noninteractive install.
- Non-Interactive Installation: > AZNFS_NONINTERACTIVE_INSTALL=1 and DEBIAN_FRONTEND=noninteractive no longer enable auto-update. To opt in, set
- Non-Interactive Installation: > AUTO_UPDATE_AZNFS=true in /opt/microsoft/aznfs/data/config.

## Limitations and caveats

- Limitations: - Lazy unmount doesn't work as expected. Lazy unmount allows a share to be unmounted even if it's in use by some application and the way it works is that kernel detaches the mounted filesystem from the file hierarchy and performs other cleanup lazily when the filesystem is not busy anymore. This means applications which have files opened on the fil
- Limitations: Unmount cleanup can be disabled by setting the env variable AZNFS_SKIP_UNMOUNT_CLEANUP to 1 and restarting the
- Limitations: aznfswatchdog service.

## Evidence and provenance

- README: https://github.com/Azure/AZNFS-mount/blob/main/README.md
- README SHA: f61712d1a676a079e4aeb18bea3c09bd439f4cf7
- Manifests: turbonfs/CMakeLists.txt
- Sampled source files: turbonfs/src/main.cpp, lib/common.sh, src/mount.aznfs.c, src/mountscript.sh
- Git tree state: captured
- Evidence fingerprint: ee9edecb1308b60ed97cc78477bc768e925760be349095bc30202d2a71584b3d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
