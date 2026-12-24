# GoogleCloudPlatform/cloud-spanner-emulator

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-spanner-emulator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:07:39+00:00

## Project purpose

Cloud Spanner Emulator provides application developers with a locally-running, _emulated_ instance of Cloud Spanner to enable local development and testing.

## Why this project is used

An open source emulator for Cloud Spanner.

## Core features

- DDL schema changes: DDL schema changes
  - Evidence: README.md#Features and Limitations
- Full SQL/DML query execution (limitations noted below): Full SQL/DML query execution (limitations noted below)
  - Evidence: README.md#Features and Limitations
- Graph Algorithms (Graph Algorithms are supported in the emulator for parsing and query validation, but they will always return an empty result set): Graph Algorithms (Graph Algorithms are supported in the emulator for parsing and query validation, but they will always return an empty result set)
  - Evidence: README.md#Features and Limitations
- DML sequence numbers: DML sequence numbers
  - Evidence: README.md#Features and Limitations
- Non-SQL read and write methods: Non-SQL read and write methods
  - Evidence: README.md#Features and Limitations
- Instance and Database admin APIs including long running operations: Instance and Database admin APIs including long running operations
  - Evidence: README.md#Features and Limitations
- Reads with stale timestamps: Reads with stale timestamps
  - Evidence: README.md#Features and Limitations
- Secondary indexes: Secondary indexes
  - Evidence: README.md#Features and Limitations
- Commit timestamps: Commit timestamps
  - Evidence: README.md#Features and Limitations
- Information schema: Information schema
  - Evidence: README.md#Features and Limitations
- Partitioned Read, Partitioned Query and Partitioned DML APIs: Partitioned Read, Partitioned Query and Partitioned DML APIs
  - Evidence: README.md#Features and Limitations
- Generated columns: Generated columns
  - Evidence: README.md#Features and Limitations
- Generated primary keys: Generated primary keys
  - Evidence: README.md#Features and Limitations
- Check constraint: Check constraint
  - Evidence: README.md#Features and Limitations
- Dataflow templates: Dataflow templates
  - Evidence: README.md#Features and Limitations

## Technology stack

- Languages: C++, Starlark, Python, Shell, Go, C, Dockerfile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, MarkupSafe, PortPicker, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/spanner, github.com/grpc-ecosystem/grpc-gateway/v2, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frontend/server/environment.h, frontend/server/handler.cc, frontend/server/handler.h, frontend/server/handler_test.cc

## Setup and usage

- Quickstart: There are multiple ways to invoke the emulator.

## Limitations and caveats

- Features and Limitations: Notable supported features:
- Features and Limitations: - Full SQL/DML query execution (limitations noted below)
- Features and Limitations: - Graph Algorithms (Graph Algorithms are supported in the emulator for parsing and query validation, but they will always return an empty result set)
- Features and Limitations: - DML sequence numbers
- Features and Limitations: - Non-SQL read and write methods
- Features and Limitations: - Instance and Database admin APIs including long running operations
- Features and Limitations: - Reads with stale timestamps
- Features and Limitations: - Partitioned Read, Partitioned Query and Partitioned DML APIs

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-spanner-emulator/blob/master/README.md
- README SHA: cca2a7e16774ac39d40b2b2498997bbf7f5ba6d6
- Manifests: go.mod, requirements.txt, third_party/spanner_pg/src/Makefile, third_party/spanner_pg/src/backend/Makefile, third_party/spanner_pg/src/bin/Makefile, third_party/spanner_pg/src/common/Makefile
- Sampled source files: frontend/server/environment.h, frontend/server/handler.cc, frontend/server/handler.h, frontend/server/handler_test.cc
- Git tree state: captured
- Evidence fingerprint: bf790f00ea07df4d3a149f96294e914a8ce417f1d0bf61301afba1ed4293f375

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
