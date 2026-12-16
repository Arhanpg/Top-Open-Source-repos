# microsoft/durabletask-go

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/durabletask-go](https://github.com/microsoft/durabletask-go)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/durabletask-go/blob/main/README.md)
- README blob SHA: 7ee2f7c2a8ec2cdced10286763e1fc17640c42c0
- README bytes captured: 51676
- README truncated at capture limit: False
- Repository ID: 537192023
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Durable Task GO SDK compatible with the Durable Task Scheduler

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T20:02:18+00:00

### Short excerpt (up to 300 words)

> You need these features This project needs Go

### README headings

- Durable Task SDK for Go
- Features
- Basic features
- Common patterns
- Advanced features
- Quick start
- Connection to DTS
- Samples
- Orchestrations in Go
- Pattern 1: Activity sequence
- Pattern 2: Fan-out and fan-in
- Pattern 3: External events
- Pattern 4: Retries and failure handling
- Selectable coroutine channels
- Deferred work and cooperative cleanup
- Orchestration management
- Durable entities
- Task versions
- Data converters
- Tags, trace context, and turn limits
- Large payloads
- Distributed tracing
- History export (preview)
- Testing orchestrations
- Production backend parity
- Development
- Clone the repository
- Build the project
- Generate the protobuf code
- NOTE: The .proto file must define: option go_package = "/internal/protos"

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Basic features

> You need these features

### Getting started and usage: Quick start

> This project needs Go

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 2,901,605 |
| Shell | 2,386 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/storage/azblob, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang-jwt/jwt/v5, github.com/google/uuid, github.com/kylelemons/godebug, github.com/pkg/browser, github.com/stretchr/testify, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace
- cmd/orchestratorvet/go.mod (capture: captured) — dependency clues: golang.org/x/mod, golang.org/x/sync, golang.org/x/tools
- samples/distributedtracing/go.mod (capture: captured) — dependency clues: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/cenkalti/backoff/v4, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang-jwt/jwt/v5, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/kylelemons/godebug, github.com/microsoft/durabletask-go, github.com/pkg/browser, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 314
- Forks at capture: 77
- Last updated: 2026-12-11T21:57:35Z
- Last pushed: 2026-12-11T18:17:22Z
- Topics: azure, durable, durable-agents, durable-entities, durable-execution, durable-task-scheduler, durable-workflows, durabletask

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/durabletask-go)
- [README](https://github.com/microsoft/durabletask-go/blob/main/README.md)
- [Issues](https://github.com/microsoft/durabletask-go/issues)
- [Releases](https://github.com/microsoft/durabletask-go/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
