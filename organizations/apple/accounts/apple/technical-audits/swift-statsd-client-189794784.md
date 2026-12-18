# apple/swift-statsd-client

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-statsd-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:02:33+00:00

## Project purpose

Swift StatsD Client is deprecated and no longer maintained. The package won't receive any critical bug and security fixes. Please migrate to another swift-metrics backend such as swift-otel, opentelemetry-swift or swift-prometheus as the replacement.

## Why this project is used

metrics backend for swift-metrics that uses the statsd protocol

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

Architecture is not interpreted in evidence-only mode. Sampled source files: Package.swift, Sources/StatsdClient/Atomics.swift, Sources/StatsdClient/StatsdClient.swift

## Setup and usage

- Getting started: Create an instance of the StatsdClient and boostrap the MetricsSystem in your application's main:
- Getting started: let statsdClient = try StatsdClient(host: host, port: port)
- Getting started: MetricsSystem.bootstrap(statsdClient)
- Getting started: See selecting a metrics backend implementation for more information.
- Getting started: Remember to also shutdown the client before you application terminates:
- Getting started: statsdClient.shutdown()

## Limitations and caveats

- Security: Please see SECURITY.md for details on the security process.

## Evidence and provenance

- README: https://github.com/apple/swift-statsd-client/blob/main/README.md
- README SHA: 50fe4e1035086041a2d98f77a1b5219760a0e44b
- Manifests: none
- Sampled source files: Package.swift, Sources/StatsdClient/Atomics.swift, Sources/StatsdClient/StatsdClient.swift
- Git tree state: captured
- Evidence fingerprint: 26654512a75ebf27a1b6cab18e41142149d82c2261a0725f8f8f64c8cea08a0b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
