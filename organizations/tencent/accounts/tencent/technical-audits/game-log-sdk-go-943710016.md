# Tencent/game-log-sdk-go

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/game-log-sdk-go
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:49:57+00:00

## Project purpose

English | 中文

## Why this project is used

English | 中文

## Core features

- Domain-based backend RS refresh support: Domain-based backend RS refresh support
  - Evidence: README.md#Features
- Synchronous reporting support: Synchronous reporting support
  - Evidence: README.md#Features
- Batch asynchronous reporting support: Batch asynchronous reporting support
  - Evidence: README.md#Features
- TGLog V1 protocol compatibility: TGLog V1 protocol compatibility
  - Evidence: README.md#Features
- TGLog V3 protocol support: TGLog V3 protocol support
  - Evidence: README.md#Features
- Compression and encryption support (V3 protocol): Compression and encryption support (V3 protocol)
  - Evidence: README.md#Features
- Graceful shutdown support: Graceful shutdown support
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/bwmarrin/snowflake, github.com/cespare/xxhash/v2, github.com/gogo/protobuf, github.com/google/uuid, github.com/juju/ratelimit, github.com/klauspost/compress, github.com/munnerz/goautoneg, github.com/oxtoacart/bpool, github.com/panjf2000/ants/v2, github.com/panjf2000/gnet/v2, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rogpeppe/go-internal, github.com/tencent/game-log-sdk-proto, github.com/valyala/bytebufferpool, github.com/zentures/cityhash, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, golang.org/x/sync, golang.org/x/sys, google.golang.org/protobuf, gopkg.in/natefinch/lumberjack.v2
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bufferpool/buffer_pool.go, bytecloser/bytecloser.go, connpool/connpool.go, connpool/connpool_test.go

## Setup and usage

- Usage: For detailed examples, please refer to: tglog/example_test.go or test/test.go

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/game-log-sdk-go/blob/main/README.md
- README SHA: 60c880e845bbef5eafaef07771181de3ea49dc08
- Manifests: go.mod, Makefile
- Sampled source files: bufferpool/buffer_pool.go, bytecloser/bytecloser.go, connpool/connpool.go, connpool/connpool_test.go
- Git tree state: captured
- Evidence fingerprint: 1fec4e424bf300501d0fc18aaee4865ac522f4afcf7d04f727c199cdd62bf990

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
