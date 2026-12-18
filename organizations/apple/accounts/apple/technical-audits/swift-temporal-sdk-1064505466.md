# apple/swift-temporal-sdk

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/swift-temporal-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:33:28+00:00

## Project purpose

Temporal is a distributed, scalable, durable, and highly available orchestration engine used to execute asynchronous, long-running business logic in a scalable and resilient way.

## Why this project is used

Swift SDK for Temporal

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Makefile, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/create-release.sh, Package.swift, scripts/run-linkage-test.sh, Snippets/DataConversion.swift

## Setup and usage

- Usage: Here's a simple example showing how to create a workflow and activity:
- Usage: import GRPCNIOTransportHTTP2Posix
- Usage: // Define an activity
- Usage: struct GreetingActivities {
- Usage: func sayHello(input: String) -> String {
- Usage: struct GreetingWorkflow {
- Usage: mutating func run(context: WorkflowContext , input: String) async throws -> String {
- Usage: let greeting = try await context.executeActivity(

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/swift-temporal-sdk/blob/main/README.md
- README SHA: a33764e9bcad02d73c7a77bf1b90f4c1cccbfd75
- Manifests: Makefile
- Sampled source files: .github/scripts/create-release.sh, Package.swift, scripts/run-linkage-test.sh, Snippets/DataConversion.swift
- Git tree state: captured
- Evidence fingerprint: 4d2c7a2f81de261af40bdf453f06a04c8095b7fb0482a6d0abc494d7701a1166

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
