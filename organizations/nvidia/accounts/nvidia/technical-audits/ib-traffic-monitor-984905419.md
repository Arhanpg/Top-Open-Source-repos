# NVIDIA/ib-traffic-monitor

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/ib-traffic-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:06:54+00:00

## Project purpose

ib-traffic-monitor is a tool to monitor the local InfiniBand device metrics under Linux operating system. It is written in C and utilizing ncurses as the TUI library.

## Why this project is used

A TUI-based utility for real-time monitoring of InfiniBand traffic and performance metrics on the local node

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ib-traffic-monitor.c, infiniband.c, infiniband.h, ncurses_utils.c

## Setup and usage

- Usage: Users can simply run ib-traffic-monitor without any options. The default refresh period is 5 seconds.
- Usage: If ib-traffic-monitor cannot not detect any valid InfiniBand device, the program will exit with error.
- Usage: $ ./ib-traffic-monitor -h
- Usage: InfiniBand Traffic Monitor - Version 1.4.1
- Usage: usage: ib-traffic-monitor [-r|--refresh ]
- Usage: -r or --refresh: specify the refresh period. the unit is second
- Usage: -e or --ethernet: show Ethernet link layer type devices. the default behavior is showing InfiniBand link layer devices only
- Usage: -m or --memory-lock: enable memory lock on application

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/ib-traffic-monitor/blob/main/README.md
- README SHA: a9fe11f5675199a4889be6bd3651a4770e4e115a
- Manifests: Makefile
- Sampled source files: ib-traffic-monitor.c, infiniband.c, infiniband.h, ncurses_utils.c
- Git tree state: captured
- Evidence fingerprint: fa3fafd6cd97a89a86487f59665bb2c889099848eb2a3b3dc9f3010fc6bc4894

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
