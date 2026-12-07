# apple/pir-service-example

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/pir-service-example
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:56:43+00:00

## Project purpose

[Live Caller ID Lookup](https://developer.apple.com/documentation/sms_and_call_reporting/getting_up-to-date_calling_and_blocking_information_for_your_app) is a new feature that allows the system to communicate with a third party service to privately retrieve information about a phone number for an incoming call. This allows the system to automatically block known spam callers and display identity information on the incoming call screen.

## Why this project is used

Example PIR service & documentation for Live Caller ID Lookup & NEURLFilter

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

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/install-lockwood-swiftformat.sh, ci/install-swiftlint.sh, Package.swift, Sources/ConstructDatabase/ConstructDatabase.swift

## Setup and usage

No setup information established.

## Limitations and caveats

- Version Compatibility: The service is designed to handle database updates gracefully:
- Version Compatibility: - When you update the database, new PIR parameters may be generated.
- Version Compatibility: - The service stores both new and old versions of the dataset.
- Version Compatibility: - Clients using old PIR parameters will continue to work with the previous version of the dataset.
- Version Compatibility: - As clients update their PIR parameters, they will automatically use the new dataset.
- Version Compatibility: For more details on maintaining PIR parameter compatibility across updates, see Reusing PIR Parameters.

## Evidence and provenance

- README: https://github.com/apple/pir-service-example/blob/main/README.md
- README SHA: cd6ab16aa7793ced4857184aa80192d0f47f0e5d
- Manifests: none
- Sampled source files: ci/install-lockwood-swiftformat.sh, ci/install-swiftlint.sh, Package.swift, Sources/ConstructDatabase/ConstructDatabase.swift
- Git tree state: captured
- Evidence fingerprint: 65c344796482d6a08b2af1a76c499de3a631df8b910e4e6242545b7fc8aa7dc1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
