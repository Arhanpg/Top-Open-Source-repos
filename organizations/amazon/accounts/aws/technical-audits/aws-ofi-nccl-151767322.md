# aws/aws-ofi-nccl

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-ofi-nccl
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:35:49+00:00

## Project purpose

AWS OFI NCCL is a plug-in which enables EC2 developers to use libfabric as a network provider while running NVIDIA's NCCL based applications.

## Why this project is used

This is a plugin which lets EC2 developers use libfabric as network provider while running NCCL applications.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, M4, Cuda, Makefile, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pygments, boto3, click, markdown-it-py, mdurl, numpy, pandas, python-dateutil, rich, shellingham, six, typer, typing_extensions
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: contrib/python/ofi_nccl/tuner/cli/main.py, src/cm/nccl_ofi_cm.cpp, src/cm/nccl_ofi_cm_reqs.cpp, src/cm/nccl_ofi_cm_resources.cpp

## Setup and usage

- Getting Started: The best way to build the plugin is to start with the latest [release
- Getting Started: package](https://github.com/aws/aws-ofi-nccl/releases). The plugin
- Getting Started: developers highly discourage customers from building directly from the
- Getting Started: HEAD of a GitHub branch, as releases go through more extensive testing
- Getting Started: than the pre-commit testing on git branches. More information about installing
- Getting Started: the plugin from a released tarball can be found in INSTALL.md.
- Getting Started: Version numbers that end in -aws have only been tested on Amazon Web
- Getting Started: Services Elastic Compute Cloud (EC2) instances and the Elastic Fabric

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-ofi-nccl/blob/master/README.md
- README SHA: aadb2be7c50ca8a69f2b128ab022184624ddd8d2
- Manifests: contrib/python/pyproject.toml, contrib/python/requirements.txt, 3rd-party/efa-gda/CUDA/Makefile, contrib/scripts/topology_aware/requirements.txt
- Sampled source files: contrib/python/ofi_nccl/tuner/cli/main.py, src/cm/nccl_ofi_cm.cpp, src/cm/nccl_ofi_cm_reqs.cpp, src/cm/nccl_ofi_cm_resources.cpp
- Git tree state: captured
- Evidence fingerprint: 887ef88000f6423b011dc25ab9f2b132aa169d72f9cd987ed78595f6795dd923

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
