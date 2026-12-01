# swiftlang/swift-format

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-format
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:52:49+00:00

## Project purpose

swift-format provides the formatting technology for SourceKit-LSP and the building blocks for doing code formatting transformations.

## Why this project is used

Formatting technology for Swift source code

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, CMake, Python, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Sources/_SwiftFormatInstructionCounter/src/InstructionsExecuted.c, Sources/SwiftFormat/Core/Attributes+Convenience.swift, Sources/SwiftFormat/Core/Context.swift, Sources/SwiftFormat/Core/DocumentationComment.swift

## Setup and usage

- Command Line Usage: The general invocation syntax for swift-format is as follows:
- Command Line Usage: swift-format [SUBCOMMAND] [OPTIONS...] [FILES...]
- Command Line Usage: The tool supports a number of subcommands, each of which has its own options
- Command Line Usage: and are described below. Descriptions of the subcommands that are available
- Command Line Usage: can also be obtained by running swift-format --help, and the description of
- Command Line Usage: a specific subcommand can be obtained by using the --help flag after the
- Command Line Usage: subcommand name; for example, swift-format lint --help.
- API Usage: swift-format can be easily integrated into other tools written in Swift.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/swiftlang/swift-format/blob/main/README.md
- README SHA: 77342ff5c7eb818932af8e469cc5861e0b189e6d
- Manifests: CMakeLists.txt, Sources/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/_SwiftFormatInstructionCounter/CMakeLists.txt, Sources/swift-format/CMakeLists.txt, Sources/SwiftFormat/CMakeLists.txt
- Sampled source files: Sources/_SwiftFormatInstructionCounter/src/InstructionsExecuted.c, Sources/SwiftFormat/Core/Attributes+Convenience.swift, Sources/SwiftFormat/Core/Context.swift, Sources/SwiftFormat/Core/DocumentationComment.swift
- Git tree state: captured
- Evidence fingerprint: 4f48d25eb2cd3d54b9e28b820d8836dfb14cf6733d514d55ed8eb82c2b1bb105

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
