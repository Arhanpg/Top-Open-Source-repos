# dotnet/dotnet-buildtools-prereqs-docker

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/dotnet-buildtools-prereqs-docker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:52:44+00:00

## Project purpose

The Dockerfiles in this repository are used for building and testing the .NET product. They are intended for the use of the .NET engineering team and not supported. Feel free to use or contribute to these Dockerfiles if they are useful to you.

## Why this project is used

Used to maintain the Docker images hosted at the mcr.microsoft.com/dotnet-buildtools/prereqs image repository

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile, Shell, PowerShell, Python, CMake, C#, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/azurelinux/4.0/net12.0/cross/openharmony/6.0/amd64/build-ohos.sh, src/ubuntu/22.04/helix/webassembly/amd64/setup-node-24.x.sh, src/ubuntu/24.04/helix/webassembly/amd64/setup-node-24.x.sh, src/ubuntu/26.04/helix/webassembly/amd64/setup-node-24.x.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/dotnet-buildtools-prereqs-docker/blob/main/README.md
- README SHA: 5b31c99e1271ac9641361a23b7734da8e38d7e0d
- Manifests: src/ubuntu/24.04/Dockerfile, src/ubuntu/26.04/Dockerfile, src/alpine/3.23/amd64/Dockerfile, src/alpine/3.23/helix/Dockerfile, src/alpine/3.24/amd64/Dockerfile, src/alpine/3.24/helix/Dockerfile
- Sampled source files: src/azurelinux/4.0/net12.0/cross/openharmony/6.0/amd64/build-ohos.sh, src/ubuntu/22.04/helix/webassembly/amd64/setup-node-24.x.sh, src/ubuntu/24.04/helix/webassembly/amd64/setup-node-24.x.sh, src/ubuntu/26.04/helix/webassembly/amd64/setup-node-24.x.sh
- Git tree state: captured
- Evidence fingerprint: c9b6050a4ef13e420c193731b40d03d014f3f6350fd4de1c1e6f525b1e8b0d87

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
