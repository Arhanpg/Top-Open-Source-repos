# swiftlang/swift-tools-protocols

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-tools-protocols
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:20:54+00:00

## Project purpose

swift-tools-protocols provides basic model types and a transport implementation for the Language Server Protocol (LSP) and Build Server Protocol (BSP).

## Why this project is used

LSP and BSP support types used by Swift toolchain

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

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/cmake-smoke-test.sh, .github/scripts/prebuild.sh, Package.swift, Sources/BuildServerProtocol/Messages.swift

## Setup and usage

- Getting Started: Build the package using swift build and run the unit tests using swift test.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/swiftlang/swift-tools-protocols/blob/main/README.md
- README SHA: cfdfd3ed03e8a12ca093e3b274b675bad37065f9
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/BuildServerProtocol/CMakeLists.txt, Sources/LanguageServerProtocol/CMakeLists.txt, Sources/LanguageServerProtocolTransport/CMakeLists.txt
- Sampled source files: .github/scripts/cmake-smoke-test.sh, .github/scripts/prebuild.sh, Package.swift, Sources/BuildServerProtocol/Messages.swift
- Git tree state: captured
- Evidence fingerprint: 663ce7e06157bf9ba1ef52e9b591431fd2236e28e9c7e06b969ebd412e51de1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
