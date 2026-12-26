# google/certificate-transparency-go

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/certificate-transparency-go
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:43:00+00:00

## Project purpose

> [!CAUTION] > This repository has reached **End of Life (EOL)** and is **unmaintained**. > No further releases, bug fixes, or security updates will be provided. > > CT log operators running Trillian/CTFE-based logs should migrate to a Static CT > implementation such as TesseraCT. > > If you need to reach us regarding this deprecation or migration, please get in > touch on Slack or by email at > google-ct-logs@googlegroups.com.

## Why this project is used

Auditing for TLS certificates (Go code)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go/compute/metadata, filippo.io/edwards25519, github.com/DATA-DOG/go-sqlmock, github.com/Masterminds/goutils, github.com/Masterminds/semver, github.com/Masterminds/sprig, github.com/VividCortex/ewma, github.com/beorn7/perks, github.com/bgentry/speakeasy, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/cheggaaa/pb/v3, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/cncf/xds/go, github.com/coreos/go-semver, github.com/coreos/go-systemd/v22, github.com/dustin/go-humanize, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/fatih/color, github.com/fullstorydev/grpcurl, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-sql-driver/mysql, github.com/gogo/protobuf, github.com/golang-jwt/jwt/v5, github.com/golang/mock, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/trillian, github.com/google/uuid, github.com/gorilla/websocket, github.com/grpc-ecosystem/go-grpc-middleware/providers/prometheus, github.com/grpc-ecosystem/go-grpc-middleware/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/golang-lru/v2, github.com/huandu/xstrings, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/jhump/protoreflect, github.com/jhump/protoreflect/v2, github.com/jonboulle/clockwork, github.com/kylelemons/godebug, github.com/letsencrypt/pkcs11key/v4, github.com/lib/pq, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/miekg/pkcs11, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/munnerz/goautoneg, github.com/mwitkow/go-proto-validators, github.com/olekukonko/cat, github.com/olekukonko/errors, github.com/olekukonko/ll, github.com/olekukonko/tablewriter, github.com/petermattis/goid, github.com/planetscale/vtprotobuf, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/pseudomuto/protoc-gen-doc, github.com/pseudomuto/protokit, github.com/rs/cors, github.com/sergi/go-diff, github.com/sirupsen/logrus, github.com/soheilhy/cmux, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spiffe/go-spiffe/v2, github.com/tmc/grpc-websocket-proxy, github.com/tomasen/realip, github.com/transparency-dev/merkle, github.com/xiang90/probing, go.etcd.io/bbolt, go.etcd.io/etcd/api/v3, go.etcd.io/etcd/client/pkg/v3, go.etcd.io/etcd/client/v3, go.etcd.io/etcd/etcdctl/v3, go.etcd.io/etcd/pkg/v3, go.etcd.io/etcd/server/v3, go.etcd.io/raft/v3, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: submission/server/main.go, client/ctclient/main.go, submission/hammer/main.go, trillian/ctfe/ct_server/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/certificate-transparency-go/blob/master/README.md
- README SHA: c203663e0ef7fbafc45dc532c78be54be6c9768f
- Manifests: go.mod, integration/Dockerfile, trillian/testdata/Makefile, trillian/examples/deployment/docker/ctfe/Dockerfile, trillian/examples/deployment/docker/envsubst/Dockerfile
- Sampled source files: submission/server/main.go, client/ctclient/main.go, submission/hammer/main.go, trillian/ctfe/ct_server/main.go
- Git tree state: captured
- Evidence fingerprint: 0a2643306457f9fccc7629aa7b2764930438721dac6e206499981a0b79555e36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
