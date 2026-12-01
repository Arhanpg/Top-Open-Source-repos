# SAP/async-profiler

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/async-profiler
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:14:22+00:00

## Project purpose

This project is a low overhead sampling profiler for Java that does not suffer from the Safepoint bias problem. It features HotSpot-specific API to collect stack traces and to track memory allocations. The profiler works with OpenJDK and other Java runtimes based on the HotSpot JVM.

## Why this project is used

Sampling CPU and HEAP profiler for Java featuring AsyncGetCallTrace + perf_events

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Java, HTML, C, Makefile, Shell, Dockerfile, Assembly, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: async-profiler, central-publishing-maven-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-source-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/converter/one/convert/Main.java, src/main/main.cpp, src/allocTracer.cpp, src/allocTracer.h

## Setup and usage

- Quick start: In a typical use case, profiling a Java application is just a matter of a running asprof with a PID of a
- Quick start: running Java process.
- Quick start: $ asprof -d 30 -f flamegraph.html
- Quick start: The above command translates to: run profiler for 30 seconds and save results to flamegraph.html
- Quick start: as an interactive Flame Graph that can be viewed in a browser.
- Quick start: [](https://htmlpreview.github.io/?https://github.com/async-profiler/async-profiler/blob/master/.assets/html/flamegraph.html)
- Quick start: Find more details in the Getting started guide.
- Basic usage: - Integrating async-profiler

## Limitations and caveats

- Supported platforms: | | Officially maintained builds | Other available ports |
- Supported platforms: | --------- | ---------------------------- | ----------------------------------------- |
- Supported platforms: | **Linux** | x64, arm64 | x86, arm32, ppc64le, riscv64, loongarch64 |
- Supported platforms: | **macOS** | x64, arm64 | |

## Evidence and provenance

- README: https://github.com/SAP/async-profiler/blob/master/README.md
- README SHA: 9eae0aec1602061b29c3ed937c9711cbda5adb61
- Manifests: Makefile, pom.xml
- Sampled source files: src/converter/one/convert/Main.java, src/main/main.cpp, src/allocTracer.cpp, src/allocTracer.h
- Git tree state: captured
- Evidence fingerprint: d5de8dba9e68e29e7510d06945bfffe79e845e033f279420269bf17350e12087

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
