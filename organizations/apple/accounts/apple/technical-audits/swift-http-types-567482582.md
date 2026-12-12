# apple/swift-http-types

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-http-types
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:52:27+00:00

## Project purpose

Swift HTTP Types are version-independent HTTP currency types designed for both clients and servers. They provide a common set of representations for HTTP requests and responses, focusing on modern HTTP features.

## Why this project is used

Version-independent HTTP currency types for Swift

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Benchmarks/Benchmarks/HTTPFieldsBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/HTTPFieldsBenchmarks/HTTPFieldsScalingBenchmarks.swift, Benchmarks/Benchmarks/HTTPFieldsBenchmarks/HTTPFieldsScalingFixtures.swift, Benchmarks/Benchmarks/HTTPTypesFoundationBenchmarks/Benchmarks.swift

## Setup and usage

- Getting Started: Add the following dependency clause to your Package.swift:
- Getting Started: .package(url: "https://github.com/apple/swift-http-types.git", from: "1.0.0")
- Getting Started: The HTTPTypes library exposes the core HTTP currency types, including HTTPRequest, HTTPResponse, and HTTPFields, as well as the HTTP/2 and HTTP/3 error code types HTTP2ErrorCode and HTTP3ErrorCode.
- Getting Started: The HTTPTypesFoundation library provides conveniences for using new HTTP types with Foundation, including bidirectional convertors between the new types and Foundation URL types, and URLSession convenience methods with the new types.
- Getting Started: The NIOHTTPTypes, NIOHTTPTypesHTTP1, and NIOHTTPTypesHTTP2 libraries provide channel handlers for translating the version-specific NIO HTTP types with the new HTTP types. They can be found in swift-nio-extras.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-http-types/blob/main/README.md
- README SHA: 1c81260f0726a679e29ac70bac9ab88ecb4831f7
- Manifests: none
- Sampled source files: Benchmarks/Benchmarks/HTTPFieldsBenchmarks/Benchmarks.swift, Benchmarks/Benchmarks/HTTPFieldsBenchmarks/HTTPFieldsScalingBenchmarks.swift, Benchmarks/Benchmarks/HTTPFieldsBenchmarks/HTTPFieldsScalingFixtures.swift, Benchmarks/Benchmarks/HTTPTypesFoundationBenchmarks/Benchmarks.swift
- Git tree state: captured
- Evidence fingerprint: 8c512105b4566d05921181325ef68c63d2ae13458d95cbcf8971b4dc5361d289

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
