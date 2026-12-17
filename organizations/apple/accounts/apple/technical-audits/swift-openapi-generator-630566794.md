# apple/swift-openapi-generator

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-openapi-generator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:28:46+00:00

## Project purpose

Generate Swift client and server code from an OpenAPI document.

## Why this project is used

Generate Swift client and server code from an OpenAPI document.

## Core features

- Works with OpenAPI Specification versions 3.0 and 3.1 and has preliminary support for version 3.2.: Works with OpenAPI Specification versions 3.0 and 3.1 and has preliminary support for version 3.2.
  - Evidence: README.md#Features
- Streaming request and response bodies enabling use cases such as JSON event streams, and large payloads without buffering.: Streaming request and response bodies enabling use cases such as JSON event streams, and large payloads without buffering.
  - Evidence: README.md#Features
- Support for JSON, multipart, URL-encoded form, base64, plain text, and raw bytes, represented as value types with type-safe properties.: Support for JSON, multipart, URL-encoded form, base64, plain text, and raw bytes, represented as value types with type-safe properties.
  - Evidence: README.md#Features
- Client, server, and middleware abstractions, decoupling the generated code from the HTTP client library and web framework.: Client, server, and middleware abstractions, decoupling the generated code from the HTTP client library and web framework.
  - Evidence: README.md#Features

## Technology stack

- Languages: Swift, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: IntegrationTest/Sources/Server/Empty.swift, IntegrationTest/Package.swift, IntegrationTest/Sources/Client/Empty.swift, IntegrationTest/Sources/Empty/Empty.swift

## Setup and usage

- Usage: Swift OpenAPI Generator can be used to generate API clients and server stubs.
- Usage: Below you can see some example code, or you can follow one of the [step-by-step tutorials][tutorials-generator].

## Limitations and caveats

- Supported platforms and minimum versions: The generator is used during development and is supported on macOS, Linux, and Windows.
- Supported platforms and minimum versions: The generated code, runtime library, and transports are supported on more
- Supported platforms and minimum versions: platforms, listed below.
- Supported platforms and minimum versions: | Component | macOS | Linux, Windows | iOS | tvOS | watchOS | visionOS | Android |
- Supported platforms and minimum versions: | ----------------------------------: | :--- | :------------ | :- | :-- | :----- | :------ | :------ |
- Supported platforms and minimum versions: | Generator plugin and CLI | ✅ 10.15+ | ✅ | ✖️ | ✖️ | ✖️ | ✖️ | ✖️ |
- Supported platforms and minimum versions: | Generated code and runtime library | ✅ 10.15+ | ✅ | ✅ 13+ | ✅ 13+ | ✅ 6+ | ✅ 1+ | ✅ |

## Evidence and provenance

- README: https://github.com/apple/swift-openapi-generator/blob/main/README.md
- README SHA: 64d9d6e97a53dee23692d13be4183020d6755606
- Manifests: Examples/manual-generation-generator-cli-example/Makefile, Examples/metrics-middleware-example/docker/Dockerfile
- Sampled source files: IntegrationTest/Sources/Server/Empty.swift, IntegrationTest/Package.swift, IntegrationTest/Sources/Client/Empty.swift
- Git tree state: captured
- Evidence fingerprint: 4bbb63a075f6b4c0c8b7b3f5fdb712ab8b3237a5c473cc13439703bea710cf74

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
