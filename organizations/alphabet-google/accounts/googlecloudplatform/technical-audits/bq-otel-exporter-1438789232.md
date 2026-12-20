# GoogleCloudPlatform/BQ-OTEL-Exporter

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/BQ-OTEL-Exporter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T12:28:03+00:00

## Project purpose

[development]: https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/component-stability.md#development

## Why this project is used

High-throughput OpenTelemetry Collector exporter for Google Cloud BigQuery. Stream OTLP traces, logs, and metrics at scale via the Storage Write API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Shell, Go Template, Python, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/bigquery, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, github.com/apache/arrow-go/v18, github.com/beorn7/perks, github.com/cenkalti/backoff/v7, github.com/cespare/xxhash/v2, github.com/dlclark/regexp2, github.com/ebitengine/purego, github.com/felixge/httpsnoop, github.com/foxboron/go-tpm-keyfiles, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-viper/mapstructure/v2, github.com/gobwas/glob, github.com/goccy/go-json, github.com/google/flatbuffers, github.com/google/go-tpm, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/go-version, github.com/hashicorp/golang-lru/v2, github.com/json-iterator/go, github.com/klauspost/compress, github.com/klauspost/cpuid/v2, github.com/knadh/koanf/maps, github.com/knadh/koanf/providers/confmap, github.com/knadh/koanf/v2, github.com/lufia/plan9stats, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pandatix/go-abnf, github.com/pierrec/lz4/v4, github.com/power-devops/perfstat, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/otlptranslator, github.com/prometheus/procfs, github.com/santhosh-tekuri/jsonschema/v6, github.com/shirou/gopsutil/v4, github.com/stretchr/testify, github.com/tklauser/go-sysconf, github.com/tklauser/numcpus, github.com/yusufpapurcu/wmi, github.com/zeebo/xxh3, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/collector/client, go.opentelemetry.io/collector/component, go.opentelemetry.io/collector/component/componentstatus, go.opentelemetry.io/collector/component/componenttest, go.opentelemetry.io/collector/config/configopaque, go.opentelemetry.io/collector/config/configoptional, go.opentelemetry.io/collector/config/configretry, go.opentelemetry.io/collector/config/configstorage, go.opentelemetry.io/collector/config/configtelemetry, go.opentelemetry.io/collector/config/configtls, go.opentelemetry.io/collector/confmap, go.opentelemetry.io/collector/connector, go.opentelemetry.io/collector/connector/connectortest, go.opentelemetry.io/collector/connector/xconnector, go.opentelemetry.io/collector/consumer, go.opentelemetry.io/collector/consumer/consumererror, go.opentelemetry.io/collector/consumer/consumertest, go.opentelemetry.io/collector/consumer/xconsumer, go.opentelemetry.io/collector/exporter, go.opentelemetry.io/collector/exporter/exporterhelper, go.opentelemetry.io/collector/exporter/exportertest, go.opentelemetry.io/collector/exporter/xexporter, go.opentelemetry.io/collector/extension, go.opentelemetry.io/collector/extension/extensioncapabilities, go.opentelemetry.io/collector/extension/extensiontest, go.opentelemetry.io/collector/extension/xextension, go.opentelemetry.io/collector/featuregate, go.opentelemetry.io/collector/internal/componentalias, go.opentelemetry.io/collector/internal/fanoutconsumer, go.opentelemetry.io/collector/internal/telemetry, go.opentelemetry.io/collector/pdata, go.opentelemetry.io/collector/pdata/pprofile, go.opentelemetry.io/collector/pdata/testdata, go.opentelemetry.io/collector/pdata/xpdata, go.opentelemetry.io/collector/pipeline, go.opentelemetry.io/collector/pipeline/xpipeline, go.opentelemetry.io/collector/processor, go.opentelemetry.io/collector/processor/processortest, go.opentelemetry.io/collector/processor/xprocessor, go.opentelemetry.io/collector/receiver, go.opentelemetry.io/collector/receiver/receivertest, go.opentelemetry.io/collector/receiver/xreceiver
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/bq-otel-backfill/main.go, cmd/bq-otel-testbench/main.go, cmd/bq-otel-validate/main.go, cmd/bq-quarantine-replay/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/BQ-OTEL-Exporter/blob/main/README.md
- README SHA: 8615225dd5f3094fec8b559633caf79cf61f292a
- Manifests: go.mod, Makefile, example/Dockerfile
- Sampled source files: cmd/bq-otel-backfill/main.go, cmd/bq-otel-testbench/main.go, cmd/bq-otel-validate/main.go, cmd/bq-quarantine-replay/main.go
- Git tree state: captured
- Evidence fingerprint: 46b28bedde62a9e7a21a22ef46f83864e70734350e96d9058d3ddd38e734d9e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
