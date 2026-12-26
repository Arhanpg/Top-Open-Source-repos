# Azure/OperationContainer

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/OperationContainer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:00:11+00:00

## Project purpose

The OperationContainer is the api that defines the functions required to run CRUD operations in any async or longrunning operations in your system. The api is already generated in go, and mocks are available for use in testing.

## Why this project is used

A client to handle long running operation state.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: buf.build/gen/go/bufbuild/protovalidate/protocolbuffers/go, buf.build/gen/go/service-hub/loggable/protocolbuffers/go, github.com/Azure/aks-middleware, github.com/antlr4-go/antlr/v4, github.com/bufbuild/protovalidate-go, github.com/go-logr/logr, github.com/go-task/slim-sprig, github.com/google/cel-go, github.com/google/go-cmp, github.com/google/pprof, github.com/grpc-ecosystem/go-grpc-middleware/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/stoewer/go-strcase, go.uber.org/mock, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: api/v1/client/client.go, api/v1/client/client_suite_test.go, api/v1/client/client_test.go, api/v1/mock/mock_client.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/OperationContainer/blob/main/README.md
- README SHA: 98613a45d0b0ca7c35174b50570167f217ae791f
- Manifests: api/go.mod, api/v1/Makefile
- Sampled source files: api/v1/client/client.go, api/v1/client/client_suite_test.go, api/v1/client/client_test.go, api/v1/mock/mock_client.go
- Git tree state: captured
- Evidence fingerprint: 00391b742af9611c892ef3d26612ef36de2a05d7a6e3febad813080c111061fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
