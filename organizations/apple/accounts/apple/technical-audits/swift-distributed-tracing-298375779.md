# apple/swift-distributed-tracing

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-distributed-tracing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:24:08+00:00

## Project purpose

A Distributed Tracing API for Swift.

## Why this project is used

Instrumentation library for Swift server applications

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, CMake, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/TracingBenchmarks/AtrributeDSLBenchmark.swift, Benchmarks/Package.swift, Package.swift, Samples/Dinner/Package.swift

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility: This project is designed in a very open and extensible manner, such that various instrumentation and tracing systems can be built on top of it.
- Compatibility: The purpose of the tracing package is to serve as common API for all tracer and instrumentation implementations. Thanks to this, libraries may only need to be instrumented once, and then be used with any tracer which conforms to this API.

## Evidence and provenance

- README: https://github.com/apple/swift-distributed-tracing/blob/main/README.md
- README SHA: 44b3ec4d980a9b2554d75ccb767e1ed0aabdfdf9
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/InMemoryTracing/CMakeLists.txt, Sources/Instrumentation/CMakeLists.txt, Sources/ServiceContextModule/CMakeLists.txt
- Sampled source files: Benchmarks/Benchmarks/TracingBenchmarks/AtrributeDSLBenchmark.swift, Benchmarks/Package.swift, Package.swift, Samples/Dinner/Package.swift
- Git tree state: captured
- Evidence fingerprint: a1e647f35c5bf9ac2103489a2a6b8cfed63833e2cdf3bda8021be9b836e10e32

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
