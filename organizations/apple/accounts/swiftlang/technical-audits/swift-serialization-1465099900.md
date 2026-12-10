# swiftlang/swift-serialization

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-serialization
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:04:03+00:00

## Project purpose

Swift Serialization is a cross-platform Swift package for serializing and deserializing Swift values directly. It's designed as an alternative to Codable with an emphasis on Embedded Swift support, enhanced performance, and adoption of modern Swift features like noncopyable types, spans, and typed throws.

## Why this project is used

Swift Serialization is a cross-platform Swift package for serializing and deserializing Swift values directly. It's designed as an alternative to Codable with an emphasis on Embedded Swift support, enhanced performance, and adoption of modern Swift features like noncopyable types, spans, and typed throws.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/JSON/Catalog.swift, Benchmarks/Benchmarks/JSON/CatalogCommon.swift, Benchmarks/Benchmarks/JSON/CoordinateFormat.swift, Benchmarks/Benchmarks/JSON/CoordinateFormatCommon.swift

## Setup and usage

- Getting Started: Add Swift Serialization as a dependency of your package:
- Getting Started: url: "https://github.com/swiftlang/swift-serialization.git",
- Getting Started: .upToNextMinor(from: "0.0.1")
- Getting Started: Then add the library to the target that needs it:
- Getting Started: .product(name: "Serialization", package: "swift-serialization"),
- Getting Started: .product(name: "SerializationJSON", package: "swift-serialization")

## Limitations and caveats

- Cross-Platform Support: Swift Serialization targets the following platforms:
- Cross-Platform Support: - Darwin (macOS, iOS, tvOS, watchOS, visionOS)

## Evidence and provenance

- README: https://github.com/swiftlang/swift-serialization/blob/main/README.md
- README SHA: 18f012276296cb7b1bf12e94ac0172ec29392aa3
- Manifests: none
- Sampled source files: Benchmarks/Benchmarks/JSON/Catalog.swift, Benchmarks/Benchmarks/JSON/CatalogCommon.swift, Benchmarks/Benchmarks/JSON/CoordinateFormat.swift, Benchmarks/Benchmarks/JSON/CoordinateFormatCommon.swift
- Git tree state: captured
- Evidence fingerprint: 8d577ac4e670da17a1e95e0bfad2e0320e8b4c293dff1610452bbe54fd249f96

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
