# swiftlang/swift-platform-executors

- Company: Apple
- Account: swiftlang
- Repository: https://github.com/swiftlang/swift-platform-executors
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T12:57:22+00:00

## Project purpose

> [!WARNING] > This package is currently still under active development.

## Why this project is used

This package provides platform-native executors for Swift Concurrency.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/IOBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/IOBenchmarks/ExecutorEnqueue.swift, Benchmarks/Benchmarks/IOBenchmarks/FileIO.swift, Benchmarks/Benchmarks/IOBenchmarks/TCPConnect.swift

## Setup and usage

- Usage: Once the relevant Swift Evolution proposal lands,
- Usage: it will be possible to replace the default main and global executors with
- Usage: executors from this package.
- Usage: To use the provided executors as the default executors in your application, add
- Usage: the following type alias to the file including your appliation's main entry point.
- Usage: import PlatformExecutors
- Usage: typealias DefaultExecutorFactory = PlatformExecutorFactory
- Usage: Be aware that if you take advantage of this option, the Dispatch main

## Limitations and caveats

- Swift Platform Executors: > This package is currently still under active development.
- Swift Platform Executors: This package provides platform-native executors for Swift Concurrency.
- Swift Platform Executors: 🚀 Swift package for Swift Concurrency executors
- Swift Platform Executors: 📦 Compatible with Swift Package Manager
- Swift Platform Executors: 📱 Supports Linux, Windows, iOS, macOS, watchOS, tvOS, visionOS, and WebAssembly (wasi-threads)
- Swift Platform Executors: 🔧 Built with Swift 6.2+, Xcode 26+
- 🔐 Security: If you discover a security vulnerability, please follow our
- 🔐 Security: for responsible disclosure.

## Evidence and provenance

- README: https://github.com/swiftlang/swift-platform-executors/blob/main/README.md
- README SHA: 3d8a2c55a653e3961c21bc7ab0f4e5aad07e88ba
- Manifests: none
- Sampled source files: Benchmarks/Benchmarks/IOBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/IOBenchmarks/ExecutorEnqueue.swift, Benchmarks/Benchmarks/IOBenchmarks/FileIO.swift, Benchmarks/Benchmarks/IOBenchmarks/TCPConnect.swift
- Git tree state: captured
- Evidence fingerprint: 1fc07a0a3e8e614246feb4ad5c7ab79220e2db3c3fe0dfba0e7316467472cb45

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
