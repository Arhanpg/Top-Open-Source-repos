# Azure/AZNFS-mount

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AZNFS-mount
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:47:24+00:00

## Project purpose

The mount helper discussed here is designed to work seamlessly with both NFSv3 and NFSv4 protocols. Its functionality spans across use cases that ensure robust handling of endpoint IP address changes for Azure Blob NFSv3 mounts and provision of a secure communication channel for Azure File NFSv4 mounts:

## Why this project is used

The mount helper discussed here is designed to work seamlessly with both NFSv3 and NFSv4 protocols. Its functionality spans across use cases that ensure robust handling of endpoint IP address changes for Azure Blob NFSv3 mounts and provision of a secure communication channel for Azure File NFSv4 mounts:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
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

- Non-Interactive Installation: - If your setup requires a noninteractive install, set the following environment variables before installing AZNFS:
- Non-Interactive Installation: For all distros, you can use:
- Non-Interactive Installation: export AZNFS_NONINTERACTIVE_INSTALL=1
- Non-Interactive Installation: For DEBIAN based distos, you can additionally use:
- Non-Interactive Installation: export DEBIAN_FRONTEND=noninteractive
- Non-Interactive Installation: > Installing noninteractively will set AUTO_UPDATE_AZNFS=true by default.

## Limitations and caveats

- Limitations: - Lazy unmount doesn't work as expected. Lazy unmount allows a share to be unmounted even if it's in use by some application and the way it works is that kernel detaches the mounted filesystem from the file hierarchy and performs other cleanup lazily when the filesystem is not busy anymore. This means applications which have files opened on the fil
- Limitations: Unmount cleanup can be disabled by setting the env variable AZNFS_SKIP_UNMOUNT_CLEANUP to 1 and restarting the
- Limitations: aznfswatchdog service.

## Evidence and provenance

- README: https://github.com/Azure/AZNFS-mount/blob/main/README.md
- README SHA: a3839e927c7806e751b100adf3b21ab0a8cd36a0
- Manifests: turbonfs/CMakeLists.txt
- Sampled source files: turbonfs/src/main.cpp, lib/common.sh, src/mount.aznfs.c, src/mountscript.sh
- Git tree state: captured
- Evidence fingerprint: 34c99aeb2adba912298aefbe386d59ea0399e7c224936803a9a876cb76c4becc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
