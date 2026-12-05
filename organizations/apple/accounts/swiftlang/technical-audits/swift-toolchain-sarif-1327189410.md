# swiftlang/swift-toolchain-sarif

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-toolchain-sarif
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:13:42+00:00

## Project purpose

The swift-toolchain-sarif package is a set of libraries for working with SARIF (Static Analysis Results Interchange Format) files, based on the the open standard available here. This package is used by the Swift front-end to generate SARIF files containing Swift diagnostics, and by the Swift driver to merge the SARIF files produced by multiple front-end invocations into a single SARIF file for each Swift module. This package can also be used by custom tools that need to manipulate SARIF files.

## Why this project is used

The swift-toolchain-sarif package is a set of libraries for working with SARIF (Static Analysis Results Interchange Format) files, based on the the open standard available here. This package is used by the Swift front-end to generate SARIF files containing Swift diagnostics, and by the Swift driver to merge the SARIF files produced by multiple front-end invocations into a single SARIF file for each Swift module. This package can also be used by custom tools that need to manipulate SARIF files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/ImmutableJSON/JSONHelpers.swift, Sources/SARIF/Artifact.swift, Sources/SARIF/ArtifactLocation.swift

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/swiftlang/swift-toolchain-sarif/blob/main/README.md
- README SHA: 64e3aea839e32856a115483a2aef11798f62ea60
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/ImmutableJSON/CMakeLists.txt, Sources/SARIF/CMakeLists.txt, Sources/SARIFMerge/CMakeLists.txt
- Sampled source files: Package.swift, Sources/ImmutableJSON/JSONHelpers.swift, Sources/SARIF/Artifact.swift, Sources/SARIF/ArtifactLocation.swift
- Git tree state: captured
- Evidence fingerprint: c37c6a108f35573da4d54687be267eba265d0f4ad770a6d9fe2d55a2c5b0f926

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
