# SAP-samples/cf-routing-samples

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cf-routing-samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:04:32+00:00

## Project purpose

The SAP Business Technology Platform (BTP) provides a runtime environment for running your applications at scale.

## Why this project is used

Samples for the Cloud Foundry runtime on SAP BTP related to application routing topics such as HTTP/2 server examples for SAP BTP, Cloud Foundry runtime in various popular programming languages. The examples include H2C and gRPC examples.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Java, Ruby, JavaScript, Procfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @grpc/grpc-js, @grpc/proto-loader, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Gradle build file, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: http2/go-grpc/main.go, http2/go-http2/main.go, http2/node-grpc/index.js, http2/node-http2/index.js

## Setup and usage

- Download and Installation: These samples are provided as source code and should be seen as starting point or reference on how to approach or solve a particular requirement.
- Download and Installation: The download from GitHub, either via Git or archive, is recommended.

## Limitations and caveats

- Known Issues: - HTTP/2 support is being rolled out globally but is not complete. In order to use the HTTP/2 samples, you need to enable a custom domain with HTTP/2 support. See our blog post HTTP/2 on the SAP BTP, Cloud Foundry runtime for more information.

## Evidence and provenance

- README: https://github.com/SAP-samples/cf-routing-samples/blob/main/README.md
- README SHA: cd229f932520920ec4dbcca47aef2fc8601e940c
- Manifests: http2/build.gradle, ip-allow-listing-route-service/go.mod, http2/go-grpc/go.mod, http2/go-http2/go.mod, http2/node-grpc/package.json, http2/node-http2/package.json
- Sampled source files: http2/go-grpc/main.go, http2/go-http2/main.go, http2/node-grpc/index.js, http2/node-http2/index.js
- Git tree state: captured
- Evidence fingerprint: 88fc5bc8967e40acff977d9b4c5eeb66c4f063e8e840f044c1402c7b4b7a1c76

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
