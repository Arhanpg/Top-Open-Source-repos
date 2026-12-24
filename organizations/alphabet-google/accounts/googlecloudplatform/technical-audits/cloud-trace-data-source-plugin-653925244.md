# GoogleCloudPlatform/cloud-trace-data-source-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-trace-data-source-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:12:59+00:00

## Project purpose

The Google Cloud Trace Data Source is a backend data source plugin for Grafana, which allows users to query and visualize their Google Cloud traces and spans in Grafana.

## Why this project is used

The Google Cloud Trace Data Source is a backend data source plugin for Grafana, which allows users to query and visualize their Google Cloud traces and spans in Grafana.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, TypeScript, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @grafana/data, @grafana/eslint-config, @grafana/google-sdk, @grafana/runtime, @grafana/tsconfig, @grafana/ui, @stylistic/eslint-plugin-ts, @swc/core, @swc/helpers, @swc/jest, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/lodash, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/resourcemanager, cloud.google.com/go/trace, copy-webpack-plugin, css-loader, eslint, eslint-config-prettier, eslint-plugin-jsdoc, eslint-plugin-react, eslint-plugin-react-hooks, eslint-webpack-plugin, fork-ts-checker-webpack-plugin, github.com/BurntSushi/toml, github.com/apache/arrow-go/v18, github.com/beorn7/perks, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/cheekybits/genny, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/cpuguy83/go-md2man/v2, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/goccy/go-json, github.com/gogo/googleapis, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/flatbuffers, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/grafana/grafana-api-golang-client, github.com/grafana/grafana-plugin-sdk-go, github.com/grafana/otel-profiling-go, github.com/grafana/pyroscope-go/godeltaprof, github.com/grpc-ecosystem/go-grpc-middleware/providers/prometheus, github.com/grpc-ecosystem/go-grpc-middleware/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-hclog, github.com/hashicorp/go-plugin, github.com/hashicorp/yamux, github.com/jaegertracing/jaeger-idl, github.com/json-iterator/go, github.com/klauspost/compress, github.com/klauspost/cpuid/v2, github.com/magefile/mage, github.com/mattetti/filebuffer, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/oklog/run, github.com/olekukonko/cat, github.com/olekukonko/errors, github.com/olekukonko/ll, github.com/olekukonko/tablewriter, github.com/pandatix/go-abnf, github.com/patrickmn/go-cache, github.com/pierrec/lz4/v4, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/russross/blackfriday/v2, github.com/smartystreets/goconvey, github.com/stretchr/objx, github.com/stretchr/testify, github.com/unknwon/bra, github.com/unknwon/com, github.com/unknwon/log, github.com/urfave/cli, github.com/zeebo/xxh3, glob, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/contrib/propagators/jaeger, go.opentelemetry.io/contrib/samplers/jaegerremote, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pkg/main.go, datasource-syncer/main.go, pkg/plugin/cloudtrace/client.go, pkg/plugin/cloudtrace/client_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-trace-data-source-plugin/blob/main/README.md
- README SHA: 0586f90ee9b084fcc1b63cd53107a64a4c643da1
- Manifests: go.mod, package.json, datasource-syncer/Dockerfile, datasource-syncer/go.mod
- Sampled source files: pkg/main.go, datasource-syncer/main.go, pkg/plugin/cloudtrace/client.go, pkg/plugin/cloudtrace/client_test.go
- Git tree state: captured
- Evidence fingerprint: a0b6dc6a4ec01a7aee1dd06bce5c9aa81539e483865a614f7854a65a465abc38

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
