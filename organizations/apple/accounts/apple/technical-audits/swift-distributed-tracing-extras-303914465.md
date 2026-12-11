# apple/swift-distributed-tracing-extras

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-distributed-tracing-extras
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:30:15+00:00

## Project purpose

> [!Important] > Swift Distributed Tracing Extras is now **deprecated and read-only**. OpenTelemetry semantic conventions moved to > swift-otel/swift-otel-semantic-conventions.

## Why this project is used

> [!Important] > Swift Distributed Tracing Extras is now **deprecated and read-only**. OpenTelemetry semantic conventions moved to > swift-otel/swift-otel-semantic-conventions.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+CloudEventsSemantics.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+CodeSemantics.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+DatabaseSemantics.swift

## Setup and usage

- Getting Started: This module is complementary to swift-distributed-tracing so you will want to depend on it (the API package).
- Getting Started: Then, you can depend on the extras package:
- Getting Started: .package(url: "https://github.com/apple/swift-distributed-tracing.git", from: "..."),
- Getting Started: .package(url: "https://github.com/apple/swift-distributed-tracing-extras.git", from: "..."),
- Getting Started: > If you are writing an application, rather than a library, you'll also want to depend on a specific tracer implementation. For available implementations refer to the swift-distributed-tracing README.md.
- Usage: The OpenTelemetry Semantic Conventions package provides span attributes to work with [OpenTelemetry's
- Usage: semantic conventions](https://github.com/open-telemetry/opentelemetry-specification/tree/v1.11.0/specification/trace/semantic_conventions).
- Usage: Semantic attributes enable users of swift-distributed-tracing to

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-distributed-tracing-extras/blob/main/README.md
- README SHA: 42b78afad50ef0058a35cd0ae24b22a6ed412277
- Manifests: none
- Sampled source files: Package.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+CloudEventsSemantics.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+CodeSemantics.swift, Sources/TracingOpenTelemetrySemanticConventions/SpanAttributes+DatabaseSemantics.swift
- Git tree state: captured
- Evidence fingerprint: 0ef6f03811561baba6257171fd3190b8c6a0dfd0295bcbf3c460860dc03e18a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
