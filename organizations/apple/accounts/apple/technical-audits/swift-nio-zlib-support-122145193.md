# apple/swift-nio-zlib-support

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-nio-zlib-support
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:12:10+00:00

## Project purpose

This package used to support depending on zlib in the Swift Package Manager. It is no longer necessary for this use-case: instead, you can use either systemLibrary targets or the SwiftPM linkerSettings flag. For examples of its use, see CNIOExtrasZlib in swift-nio-extras.

## Why this project is used

This package used to support depending on zlib in the Swift Package Manager. It is no longer necessary for this use-case: instead, you can use either systemLibrary targets or the SwiftPM linkerSettings flag. For examples of its use, see CNIOExtrasZlib in swift-nio-extras.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift

## Setup and usage

- Usage: This is a package just to be able to use zlib with SwiftPM.
- Usage: To use this package, add this to your Package.swift in dependencies:
- Usage: .package(url: "https://github.com/apple/swift-nio-zlib-support.git", from: "1.0.0"),

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-nio-zlib-support/blob/main/README.md
- README SHA: 30722855e5d0fbaa59e96ec7b2f893c4bfa1e086
- Manifests: none
- Sampled source files: Package.swift
- Git tree state: captured
- Evidence fingerprint: 3f87ea9ad4bc6276bfec172af10d14a78e3dc464d9e746bcbb50389535b27fa8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
