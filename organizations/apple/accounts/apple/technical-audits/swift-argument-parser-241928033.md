# apple/swift-argument-parser

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-argument-parser
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:14:41+00:00

## Project purpose

Begin by declaring a type that defines the information that you need to collect from the command line. Decorate each stored property with one of ArgumentParser's property wrappers, and then declare conformance to ParsableCommand and add the @main attribute. (Note, for async renditions of run, conform to AsyncParsableCommand rather than ParsableCommand.) Finally, implement your command's logic in the run() method.

## Why this project is used

Straightforward, type-safe argument parsing for Swift

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Shell, Roff, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Tools/generate-manual/DSL/Core/Container.swift, Tools/generate-manual/DSL/Core/Empty.swift, Tools/generate-manual/DSL/Core/ForEach.swift, Tools/generate-manual/DSL/Core/MDocASTNodeWrapper.swift

## Setup and usage

- Usage: Begin by declaring a type that defines the information
- Usage: that you need to collect from the command line.
- Usage: Decorate each stored property with one of ArgumentParser's property wrappers,
- Usage: and then declare conformance to ParsableCommand and add the @main attribute.
- Usage: (Note, for async renditions of run, conform to AsyncParsableCommand rather
- Usage: than ParsableCommand.)
- Usage: Finally, implement your command's logic in the run() method.
- Usage: import ArgumentParser

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-argument-parser/blob/main/README.md
- README SHA: b8dda6777b24d30d6f7c13c3cd4c862c4b753b16
- Manifests: CMakeLists.txt, Examples/CMakeLists.txt, Sources/CMakeLists.txt, Tests/CMakeLists.txt, cmake/modules/CMakeLists.txt, Sources/ArgumentParser/CMakeLists.txt
- Sampled source files: Tools/generate-manual/DSL/Core/Container.swift, Tools/generate-manual/DSL/Core/Empty.swift, Tools/generate-manual/DSL/Core/ForEach.swift, Tools/generate-manual/DSL/Core/MDocASTNodeWrapper.swift
- Git tree state: captured
- Evidence fingerprint: 0bb0af460726460600c609836964ffa74aad30bcadd60c5aa65d6778b624ebfb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
