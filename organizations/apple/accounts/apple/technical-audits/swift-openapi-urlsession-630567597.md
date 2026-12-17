# apple/swift-openapi-urlsession

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-openapi-urlsession
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:34:13+00:00

## Project purpose

A client transport that uses the URLSession type from the Foundation framework to perform HTTP operations.

## Why this project is used

URLSession transport for Swift OpenAPI Generator.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/OpenAPIURLSession/BufferedStream/BufferedStream.swift, Sources/OpenAPIURLSession/BufferedStream/Lock.swift, Sources/OpenAPIURLSession/URLSessionBidirectionalStreaming/BidirectionalStreamingURLSessionDelegate.swift

## Setup and usage

- Usage: Add the package dependency in your Package.swift:
- Usage: .package(url: "https://github.com/apple/swift-openapi-urlsession", from: "1.0.0"),
- Usage: Next, in your target, add OpenAPIURLSession to your dependencies:
- Usage: .target(name: "MyTarget", dependencies: [
- Usage: .product(name: "OpenAPIURLSession", package: "swift-openapi-urlsession"),
- Usage: Then, to get started, check out URLSessionTransport.

## Limitations and caveats

- Supported platforms and minimum versions: | macOS | Linux, Windows | iOS | tvOS | watchOS | visionOS |
- Supported platforms and minimum versions: | :-: | :-: | :-: | :-: | :-: | :-: |
- Supported platforms and minimum versions: | ✅ 10.15+ | ✅ | ✅ 13+ | ✅ 13+ | ✅ 6+ | ✅ 1+ |
- Supported platforms and minimum versions: Note: Streaming support only available on macOS 12+, iOS 15+, tvOS 15+, watchOS 8+, and visionOS 1+. For streaming support on Linux, please use the AsyncHTTPClient Transport

## Evidence and provenance

- README: https://github.com/apple/swift-openapi-urlsession/blob/main/README.md
- README SHA: 3f268c1f4cd481b4f49ab2274d50fd95fccfc4b0
- Manifests: none
- Sampled source files: Package.swift, Sources/OpenAPIURLSession/BufferedStream/BufferedStream.swift, Sources/OpenAPIURLSession/BufferedStream/Lock.swift, Sources/OpenAPIURLSession/URLSessionBidirectionalStreaming/BidirectionalStreamingURLSessionDelegate.swift
- Git tree state: captured
- Evidence fingerprint: b7cb1554de54958f56cfb2578d1d03ed534a194a33047335a58e953b71d3d1c3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
