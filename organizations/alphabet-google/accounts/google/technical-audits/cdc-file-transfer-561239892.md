# google/cdc-file-transfer

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cdc-file-transfer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:27:24+00:00

## Project purpose

Born from the ashes of Stadia, this repository contains tools for syncing and streaming files from Windows to Windows or Linux. The tools are based on Content Defined Chunking (CDC), in particular FastCDC, to split up files into chunks.

## Why this project is used

Tools for synching and streaming files from Windows to Linux

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Starlark, Batchfile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, absl_helper/jedec_size_flag.cc, absl_helper/jedec_size_flag.h, cdc_fuse_fs/asset.cc

## Setup and usage

- Getting Started: Download the precompiled binaries from the
- Getting Started: Windows device and unzip them. The Linux binaries are automatically deployed
- Getting Started: to ~/.cache/cdc-file-transfer by the Windows tools. There is no need to manually
- Getting Started: deploy them. We currently provide Linux binaries compiled on
- Getting Started: Github's latest Ubuntu version.
- Getting Started: If the binaries work for you, you can skip the following two sections.
- Getting Started: Alternatively, the project can be built from source. Some binaries have to be
- Getting Started: built on Windows, some on Linux.

## Limitations and caveats

- Supported Platforms: | cdc_rsync | From | To |
- Supported Platforms: |:-----------------------------|:--------------------:|:--------------------:|
- Supported Platforms: | Windows x86_64 | &check; | &check; 1 |
- Supported Platforms: | Ubuntu 22.04 x86_64 | &cross; 2 | &check; |
- Supported Platforms: | Ubuntu 22.04 aarch64 | &cross; | &cross; |
- Supported Platforms: | macOS 13 x86_64 3 | &cross; | &cross; |
- Supported Platforms: | macOS 13 aarch64 3 | &cross; | &cross; |
- Supported Platforms: | cdc_stream | From | To |

## Evidence and provenance

- README: https://github.com/google/cdc-file-transfer/blob/main/README.md
- README SHA: 94837f5a5f65f356671849f2793883df22754725
- Manifests: none
- Sampled source files: absl_helper/jedec_size_flag.cc, absl_helper/jedec_size_flag.h, cdc_fuse_fs/asset.cc
- Git tree state: captured
- Evidence fingerprint: 9ae01162881940dd3e9ed93ba21da597501cbae0fa21983300cbdb06b3f27f4e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
