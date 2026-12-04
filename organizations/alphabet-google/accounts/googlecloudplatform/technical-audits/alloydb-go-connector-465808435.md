# GoogleCloudPlatform/alloydb-go-connector

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/alloydb-go-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:47:13+00:00

## Project purpose

[ci-badge]: https://github.com/GoogleCloudPlatform/alloydb-go-connector/actions/workflows/tests.yaml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/alloydb-go-connector/actions/workflows/tests.yaml?query=event%3Apush+branch%3Amain [pkg-badge]: https://pkg.go.dev/badge/cloud.google.com/go/alloydbconn.svg [pkg-docs]: https://pkg.go.dev/cloud.google.com/go/alloydbconn

## Why this project is used

A Go library for connecting securely to your AlloyDB instances

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/alloydb, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: credentials_test.go, database_sql_public_ip_test.go, database_sql_test.go, debug/debug.go

## Setup and usage

- Quick Start: go get cloud.google.com/go/alloydbconn
- Quick Start: Connect using the standard database/sql package:
- Quick Start: "cloud.google.com/go/alloydbconn/driver/postgres"
- Quick Start: // Register the AlloyDB driver with the name "alloydb"
- Quick Start: // Uses Private IP by default. See Network Options below for details.
- Quick Start: cleanup, err := postgres.RegisterDriver("alloydb")
- Quick Start: // Instance URI format:
- Quick Start: // projects/PROJECT/locations/REGION/clusters/CLUSTER/instances/INSTANCE

## Limitations and caveats

- Support Policy: This project follows semantic versioning. We release a new
- Support Policy: version monthly with features, bug fixes, and security updates. If no new
- Support Policy: features are added, we still release a PATCH version with updated dependencies.
- Support Policy: We recommend always using the latest version.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/alloydb-go-connector/blob/main/README.md
- README SHA: 568e3628958cd6f42e274ec3331853a14aad1472
- Manifests: go.mod
- Sampled source files: credentials_test.go, database_sql_public_ip_test.go, database_sql_test.go, debug/debug.go
- Git tree state: captured
- Evidence fingerprint: bc4a7dda5ff9a6b8fe9f581dd15422e7ccb019edb974564f887e306edc6e0a5b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
