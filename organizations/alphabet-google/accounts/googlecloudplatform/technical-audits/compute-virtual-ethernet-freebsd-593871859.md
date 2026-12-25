# GoogleCloudPlatform/compute-virtual-ethernet-freebsd

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-virtual-ethernet-freebsd
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:25:32+00:00

## Project purpose

Google Virtual NIC (gVNIC) is a virtual network interface designed specifically for Compute Engine. It is required to support per VM Tier1 networking performance, and for using certain VM shapes. gve is the driver for gVNIC.

## Why this project is used

Compute Engine Virtual Ethernet FreeBSD driver.

## Core features

- RX checksum offload: RX checksum offload
  - Evidence: README.md#Features
- TX chesksum offload: TX chesksum offload
  - Evidence: README.md#Features
- Changing queue count: Changing queue count
  - Evidence: README.md#Features
- Changing ring size: Changing ring size
  - Evidence: README.md#Features
- 4K RX Buffers: 4K RX Buffers
  - Evidence: README.md#Features

## Technology stack

- Languages: C, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build_src.sh, gve.h, gve_adminq.c, gve_adminq.h

## Setup and usage

- Installation: The following instructions are for installing the driver as an out-of-tree module.
- Installation: They refer to the gcloud command, but many of them can also be performed on the web UI.
- Installation: 1. Create a FreeBSD 13 instance in your project, log into it, and become root.
- Installation: 2. Install bash: pkg install bash.
- Installation: 3. Install git: pkg install git and then clone this repository and cd into it.
- Installation: 4. Run ./build_src.sh; this should create a build/ directory.
- Installation: 5. Run make -C build/ to compile the driver and verify that a gve.ko exists in
- Installation: 6. To have the driver automatically load on boot, run:

## Limitations and caveats

- Limitations: gve does not yet support the following features:
- Limitations: * Ability to change RSS config from userspace
- Limitations: * Polling (4) support

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-virtual-ethernet-freebsd/blob/main/README.md
- README SHA: 87c67b1a3411321fb22d9bf3b824f217370b5574
- Manifests: Makefile
- Sampled source files: build_src.sh, gve.h, gve_adminq.c, gve_adminq.h
- Git tree state: captured
- Evidence fingerprint: fddc5935898e0af8bf3cea824b5450ced8b94e1be70d5d91db3a43bb1d8752cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
