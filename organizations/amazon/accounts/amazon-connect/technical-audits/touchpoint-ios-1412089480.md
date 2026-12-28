# amazon-connect/touchpoint-ios

- Company: Amazon
- Account: amazon-connect
- Repository: https://github.com/amazon-connect/touchpoint-ios
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T03:13:47+00:00

## Project purpose

Native iOS SDK for Amazon Connect Customer Touchpoint: chat, outbound voice, and Live Sync, as separately linkable Swift packages so an app pays only for the modalities it uses.

## Why this project is used

Amazon Connect Customer Touchpoint SDK for iOS: chat, in-app voice and Live Sync for Amazon Connect contact centres, as Swift packages.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Swift, Shell, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/sha256-js, @aws-sdk/client-cloudformation, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-connect, @aws-sdk/client-secrets-manager, @aws-sdk/client-sts, @aws-sdk/credential-providers, @smithy/signature-v4, @types/aws-lambda, @types/node, amazon-connect-acxd-sdk, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, tsx, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Demo/backend/bin/app.ts, Demo/backend/lambda/acxd-deploy/index.ts, Demo/backend/lambda/demo-api/index.ts, Demo/backend/lib/agent-stack.ts

## Setup and usage

- Installation: Add the package with Swift Package Manager and depend on the products you use:
- Installation: .package(url: "https://github.com/amazon-connect/touchpoint-ios", from: "1.0.0"),
- Installation: .target(name: "MyApp", dependencies: [
- Installation: .product(name: "TouchpointChat", package: "touchpoint-ios"),
- Installation: .product(name: "TouchpointVoice", package: "touchpoint-ios"), // only if you call
- Installation: .product(name: "TouchpointLiveSync", package: "touchpoint-ios"), // only if you use Live Sync
- Installation: The package depends on the Connect chat SDK, which is built on the AWS SDK for Swift:
- Installation: - Package resolution downloads the AWS SDK for Swift repository. It takes about 3 GB in SwiftPM's

## Limitations and caveats

- Security: To report a potential security issue, use the AWS
- Security: vulnerability reporting page; please do
- Security: **not** create a public GitHub issue. What the SDK protects, and what your app and backend must do, is
- Security: in the security guide.

## Evidence and provenance

- README: https://github.com/amazon-connect/touchpoint-ios/blob/main/README.md
- README SHA: f12dd9a598810f7f8f2b8cb13cd147f22bf56eb5
- Manifests: Makefile, Demo/backend/package.json
- Sampled source files: Demo/backend/bin/app.ts, Demo/backend/lambda/acxd-deploy/index.ts, Demo/backend/lambda/demo-api/index.ts, Demo/backend/lib/agent-stack.ts
- Git tree state: captured
- Evidence fingerprint: 6038410f99c6bb9c14420cba3c215643983b7f954c8637a1d39635dd0805ba59

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
