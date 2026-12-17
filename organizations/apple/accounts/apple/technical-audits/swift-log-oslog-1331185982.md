# apple/swift-log-oslog

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-log-oslog
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:47:33+00:00

## Project purpose

A swift-log backend implementation for Darwin OSLog.

## Why this project is used

A privacy aware Swift Log backend that writes to OSLog.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Benchmarks.swift, Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Bridge.swift, Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Pure.swift, Benchmarks/OSLog/Package.swift

## Setup and usage

- Usage: Add dependency to the Package.swift:
- Usage: .package(url: "https://github.com/apple/swift-log-oslog", .upToNextMinor(from: "0.1.0"))
- Usage: .product(name: "SensitivityAttribute", package: "swift-log-oslog")
- Usage: Then import SensitivityAttribute and start logging:
- Usage: import SensitivityAttribute
- Usage: let redactingLogger = Logger(label: "my_app", factory: { label in
- Usage: wrapping: StreamLogHandler.standardOutput(label: label)
- Usage: redactingLogger.info("Hello, world", metadata: [

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-log-oslog/blob/main/README.md
- README SHA: f6584eae09e63c913c26f0dbedd8dcd92060c698
- Manifests: none
- Sampled source files: Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Benchmarks.swift, Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Bridge.swift, Benchmarks/OSLog/Benchmarks/OSLogBenchmarks/Pure.swift, Benchmarks/OSLog/Package.swift
- Git tree state: captured
- Evidence fingerprint: 47fb393c2c8ceba1731a3aaa7aad89c8efcfcadb54e2ff08c871c6a552d3eaab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
