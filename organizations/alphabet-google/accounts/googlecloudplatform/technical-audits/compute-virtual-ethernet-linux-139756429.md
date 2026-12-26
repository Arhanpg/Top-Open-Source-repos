# GoogleCloudPlatform/compute-virtual-ethernet-linux

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-virtual-ethernet-linux
- Default branch: release
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:19:12+00:00

## Project purpose

This repository contains the source for building an out-of-tree Linux kernel module for the Compute Engine Virtual Ethernet device.

## Why this project is used

Compute Engine Virtual Ethernet Linux driver.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, SmPL, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: build_src.sh, google/gve/gve.h, google/gve/gve_adminq.c, google/gve/gve_adminq.h

## Setup and usage

- RPM/DEB Package Installation: Official GVE releases can be found here. GVE releases support installation as either a DEB or an RPM.
- RPM/DEB Package Installation: Download the target release and run
- RPM/DEB Package Installation: sudo rpm -ivh gve- -1dkms.noarch.rpm
- RPM/DEB Package Installation: to install as an RPM, or
- RPM/DEB Package Installation: sudo dpkg -i gve-dkms_ _all.deb
- RPM/DEB Package Installation: to install as a DEB. VERSION above is simply the GVE release version that was downloaded, say, 1.4.6.
- RPM/DEB Package Installation: Depending on the distro, installing the package might not load the driver. If the driver has not been loaded, refer to Loading the Driver.
- Compilation and Installation: Once kernel headers are installed, GVE can be compiled and loaded.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-virtual-ethernet-linux/blob/release/README.md
- README SHA: 14a5e5f57ed60b0ffb397c6f4728c408763efab5
- Manifests: build/Makefile, google/Makefile, google/gve/Makefile
- Sampled source files: build_src.sh, google/gve/gve.h, google/gve/gve_adminq.c, google/gve/gve_adminq.h
- Git tree state: captured
- Evidence fingerprint: 62d66dae0ef7cf62dc32889c8e68a421e3f4562bbc1abdaac731a3fef25166d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
