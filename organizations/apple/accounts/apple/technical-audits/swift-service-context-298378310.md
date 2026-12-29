# apple/swift-service-context

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-service-context
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T00:12:32+00:00

## Project purpose

> **This package is now a thin compatibility layer.** The implementation of ServiceContext moved into > swift-distributed-tracing, where the type is named > InstrumentationContext. import ServiceContextModule keeps compiling and behaving exactly as it does > today, with no code changes required. > > New projects, and existing ones that can freely update their code, should depend on > swift-distributed-tracing directly and use InstrumentationContext (or Tracing, if they also need > spans) instead of adding this package.

## Why this project is used

Minimal type-safe context propagation container

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/ServiceContextBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/ServiceContextBenchmarks/PassAroundStaticStrings.swift, Benchmarks/Benchmarks/ServiceContextBenchmarks/Shared.swift, Benchmarks/Package.swift

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-service-context/blob/main/README.md
- README SHA: 3302d69c176899ded113c3123562ad4acfe97b93
- Manifests: none
- Sampled source files: Benchmarks/Benchmarks/ServiceContextBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/ServiceContextBenchmarks/PassAroundStaticStrings.swift, Benchmarks/Benchmarks/ServiceContextBenchmarks/Shared.swift, Benchmarks/Package.swift
- Git tree state: captured
- Evidence fingerprint: 96bfb5b24d8aeaa0b8c30c1ea89ab53888e2c4ef18614ef44c26de596556ca07

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
