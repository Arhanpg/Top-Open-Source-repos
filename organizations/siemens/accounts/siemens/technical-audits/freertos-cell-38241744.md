# siemens/freertos-cell

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/freertos-cell
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:10:41+00:00

## Project purpose

FreeRTOS is a real time operation system for embedded systems. It is widely used on ARM based microprocessor boards. Jailhouse is a partitioning Hypervisor based on Linux. For more information on both systems refer to the corresponding web pages.

## Why this project is used

FreeRTOS for Jailhouse Cells

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Assembly, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.c, freertos-runtime/printf-stdarg.c, freertos-runtime/printf-stdarg.h, freertos-runtime/serial.c

## Setup and usage

No setup information established.

## Limitations and caveats

- Porting to other platforms: If you plan to get the whole system running on other hardware bases you have to take
- Porting to other platforms: into consideration the following items:
- Porting to other platforms: - Modify the serial interface access
- Porting to other platforms: - Your hardware needs a GIC (Generic Interrupt Controller) module
- Porting to other platforms: - Of course you need a SoC with virtualization support
- Porting to other platforms: - It must be possible to switch the CPUs online/offline

## Evidence and provenance

- README: https://github.com/siemens/freertos-cell/blob/master/README.md
- README SHA: 0c56473028c9170060ecc553eff7be3e5abb15a0
- Manifests: Makefile
- Sampled source files: main.c, freertos-runtime/printf-stdarg.c, freertos-runtime/printf-stdarg.h, freertos-runtime/serial.c
- Git tree state: captured
- Evidence fingerprint: 3a53f4c0e2b23caac8bc62e8838287c13521d58d600241138b82181555b1e7e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
