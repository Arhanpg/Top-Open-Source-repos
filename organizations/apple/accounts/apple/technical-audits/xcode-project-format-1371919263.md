# apple/xcode-project-format

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/xcode-project-format
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:55:44+00:00

## Project purpose

xcode-project-format is a Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj format. It models the format as a rich set of value types nested under a single namespace, XCSchema, so consumers get precise, typed access to a project's structure instead of hand-parsing JSON.

## Why this project is used

A Swift library for reading, writing, and manipulating Xcode's JSON-based project.xcproj format.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/Library/Schema/BuildFiles/BuildFile.swift, Sources/Library/Schema/BuildFiles/BuildFileAttributes.swift, Sources/Library/Schema/BuildPhaseReferences/ProjectBuildPhaseReference.swift

## Setup and usage

- Installation: Add the package as a dependency in your Package.swift:
- Installation: .package(url: "https://github.com/apple/xcode-project-format/", from: "0.1.0")
- Usage: import XcodeProjectFormat
- Usage: func listTargets(in projectURL: URL) throws {
- Usage: let projectData = try Data(contentsOf: projectURL)
- Usage: let project = try XCSchema.Project(jsonRepresentation: projectData)
- Usage: for target in project.targets {
- Usage: You'll find types for folders, file references, groups, targets, build phases, build rules, and the rest of the Xcode project model within this package.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/xcode-project-format/blob/main/README.md
- README SHA: a232c12f6da7b2d07219232a5a24819e4bd65c69
- Manifests: none
- Sampled source files: Package.swift, Sources/Library/Schema/BuildFiles/BuildFile.swift, Sources/Library/Schema/BuildFiles/BuildFileAttributes.swift, Sources/Library/Schema/BuildPhaseReferences/ProjectBuildPhaseReference.swift
- Git tree state: captured
- Evidence fingerprint: 8b53e974fedec01586c44c8dedb3ef2e45c5d4ebcb69061b3d2810c2082573ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
