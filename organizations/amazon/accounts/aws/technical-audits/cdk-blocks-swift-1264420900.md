# aws/cdk-blocks-swift

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/cdk-blocks-swift
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:25:16+00:00

## Project purpose

A Swift Package and code generator that produces type-safe Swift client code from an AWS CDK Blocks spec. It reads your spec at build time and emits idiomatic Swift structs, enums, and async throws API methods that call your backend with full type safety on iOS and macOS.

## Why this project is used

Swift native SDK for aws-blocks — generates type-safe clients from your Blocks spec via SwiftPM build and command plugins.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, aws-cdk-blocks, aws-cdk-lib, concurrently, constructs, esbuild, tsx, typescript, vite, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Demo/typescript-demo/src/index.ts, Demo/typescript-demo/cdk-blocks/index.ts, Demo/typescript-demo/cdk-blocks/scripts/server.ts, Demo/swift-demo/App.swift

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms: | Platform | Min version | Cookie storage |
- Supported Platforms: | iOS | 16.0 | Keychain Services |
- Supported Platforms: | macOS | 13.0 | Keychain Services |
- Supported Platforms: Linux, watchOS and tvOS are not supported: the runtime relies on Foundation's URLSession and Apple's Keychain Services.

## Evidence and provenance

- README: https://github.com/aws/cdk-blocks-swift/blob/main/README.md
- README SHA: 1da9676267bcdf941cc27b90d1a5d45c5648a167
- Manifests: Demo/typescript-demo/package.json, Demo/typescript-demo/cdk-blocks/package.json
- Sampled source files: Demo/typescript-demo/src/index.ts, Demo/typescript-demo/cdk-blocks/index.ts, Demo/typescript-demo/cdk-blocks/scripts/server.ts, Demo/swift-demo/App.swift
- Git tree state: captured
- Evidence fingerprint: e67336e473b43d442feb5e8443983085bb7ca04d815af993b748335bf3d6f0e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
