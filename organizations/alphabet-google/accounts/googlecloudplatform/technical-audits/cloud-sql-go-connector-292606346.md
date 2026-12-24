# GoogleCloudPlatform/cloud-sql-go-connector

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-go-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:14:34+00:00

## Project purpose

[ci-badge]: https://github.com/GoogleCloudPlatform/cloud-sql-go-connector/actions/workflows/tests.yaml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/cloud-sql-go-connector/actions/workflows/tests.yaml?query=event%3Apush+branch%3Amain [pkg-badge]: https://pkg.go.dev/badge/cloud.google.com/go/cloudsqlconn.svg [pkg-docs]: https://pkg.go.dev/cloud.google.com/go/cloudsqlconn [codelab-badge]: https://img.shields.io/badge/Open%20In%20Codelab-blue?labelColor=grey&style=flat&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAMAAABEpIrGAAAAyVBMVEX////////////////////////+8/L0oZrrTkHqQzXzlY13yKEPnVgdo2KHzqvw+fX4xMDtWk604MssqWz73NnvcWdKtYHS7eD85+ZowpayncOWapvVS0360MzD5tWW1LZxo/dChfSLaKHfR0FMhe2rY4TyiYBlm/bQ4Pz+7sD7xCPPthRJpkegwvl9q/fn8P7+9+D80VL7vASisCQsoU4spV393YHPwDm40ftNjPX7wBP95qHz9/7/++/b6P3+8tD8zUKIsvj81WJbutStAAAABnRSTlMAIKDw/zDiNY+eAAAA+klEQVR4AbzRRYICMRRF

## Why this project is used

A Go library for connecting securely to your Cloud SQL instances

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/cloudsqlconn, cloud.google.com/go/compute/metadata, cloud.google.com/go/monitoring, cloud.google.com/go/sql, filippo.io/edwards25519, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-sql-driver/mysql, github.com/golang-sql/civil, github.com/golang-sql/sqlexp, github.com/golang/groupcache, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/microsoft/go-mssqldb, github.com/shopspring/decimal, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/actions/resolve-job-url/resolve-job-url.js, .github/actions/resolve-job-url/resolve-job-url.test.js, build.sh, credentials_universe_test.go

## Setup and usage

- Installation: > **The Cloud SQL Go Connector requires Go 1.26 or later.** Go 1.25 is no
- Installation: > longer supported, because required security fixes in golang.org/x/crypto
- Installation: > (v0.56.0+) and other dependencies need Go 1.26. See [Supported Go
- Installation: > Versions](#supported-go-versions).
- Installation: You can install this repo with go get:
- Installation: go get cloud.google.com/go/cloudsqlconn
- Usage: This package provides several functions for authorizing and encrypting
- Usage: connections. These functions can be used with your database driver to connect to

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-go-connector/blob/main/README.md
- README SHA: 98bbbaa94a567843318c1d6c226cd563cbdea0ee
- Manifests: go.mod, examples/cloudrun/mysql/Dockerfile, examples/cloudrun/mysql/go.mod, examples/cloudrun/postgres/Dockerfile, examples/cloudrun/postgres/go.mod, examples/cloudrun/sqlserver/Dockerfile
- Sampled source files: .github/actions/resolve-job-url/resolve-job-url.js, .github/actions/resolve-job-url/resolve-job-url.test.js, build.sh, credentials_universe_test.go
- Git tree state: captured
- Evidence fingerprint: 6271f2a4e9f5f761d68f01c03e95ed2679ad832b6e37e4dda55bf4e5e35f283d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
