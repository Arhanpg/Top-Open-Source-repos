# siemens/jailhouse

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/jailhouse
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:02:12+00:00

## Project purpose

JAILHOUSE =========

## Why this project is used

Linux-based partitioning hypervisor

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, Assembly, Makefile, Shell, Roff
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: driver/main.c, inmates/lib/alloc.c, inmates/lib/arm-common/gic-v2.c, inmates/lib/arm-common/gic-v3.c

## Setup and usage

- Installation: It is recommended to install all of Jailhouse on your target machine. That will
- Installation: take care of a kernel module, the firmware, tools etc. Just call
- Installation: from the top-level directory.
- Installation: The traditional Linux cross-compilation (i.e. ARCH= and CROSS_COMPILE=) and
- Installation: installation (i.e. DESTDIR=) flags are supported as well.
- Running without Installation: Except for the hypervisor image jailhouse*.bin, that has to be available in
- Running without Installation: the firmware search path, you can run Jailhouse from the build directory.
- Running without Installation: If you cannot or do not want to use make install, you can either install just

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/jailhouse/blob/master/README.md
- README SHA: dc2c3afa718ec409cdc1ea479ecac728a939c148
- Manifests: Makefile, setup.py, configs/Makefile, driver/Makefile, hypervisor/Makefile, inmates/Makefile
- Sampled source files: driver/main.c, inmates/lib/alloc.c, inmates/lib/arm-common/gic-v2.c, inmates/lib/arm-common/gic-v3.c
- Git tree state: captured
- Evidence fingerprint: 7eea774266dd79cacc0d17be9dbd50bfa08d934776c978d3bbf3e3034629098e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
