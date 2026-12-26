# NVIDIA/go-ratelimit

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/go-ratelimit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:52:11+00:00

## Project purpose

NVIDIA® go-ratelimit is a comprehensive, Redis-based rate limiting library for Go HTTP services. It provides high-performance, distributed rate limiting with support for both request count and bandwidth (bytes served) limits, making it ideal for protecting APIs and managing resource consumption in cloud-native applications.

## Why this project is used

High-performance distributed rate limiting library for Go with Redis backend, sliding window algorithm, and dynamic configuration support

## Core features

- **Dual Rate Limiting**: Limits both request count and response size (bytes served): **Dual Rate Limiting**: Limits both request count and response size (bytes served)
  - Evidence: README.md#Features
- **Sliding Window Algorithm**: More accurate than fixed windows, prevents traffic spikes at window boundaries: **Sliding Window Algorithm**: More accurate than fixed windows, prevents traffic spikes at window boundaries
  - Evidence: README.md#Features
- **Redis-Based**: Works across multiple server instances in a distributed environment: **Redis-Based**: Works across multiple server instances in a distributed environment
  - Evidence: README.md#Features
- **Resilient Fallback**: Maintains rate limits in memory if Redis becomes unavailable: **Resilient Fallback**: Maintains rate limits in memory if Redis becomes unavailable
  - Evidence: README.md#Features
- **Dynamic Per-Client Configuration**: Customize rate limits for each client at runtime: **Dynamic Per-Client Configuration**: Customize rate limits for each client at runtime
  - Evidence: README.md#Features
- **RFC Compliant Headers**: Returns standard rate limit headers for client awareness: **RFC Compliant Headers**: Returns standard rate limit headers for client awareness
  - Evidence: README.md#Features
- **Customizable Key Generation**: Limit by client ID, IP address, route, or any combination: **Customizable Key Generation**: Limit by client ID, IP address, route, or any combination
  - Evidence: README.md#Features
- **Header-Based Rate Limiting**: Rate limit by any HTTP header (API key, tenant ID, custom fields, etc.): **Header-Based Rate Limiting**: Rate limit by any HTTP header (API key, tenant ID, custom fields, etc.)
  - Evidence: README.md#Features
- **Advanced Header Options**: Sanitizers, prefixes, fallbacks, and composite keys from multiple headers: **Advanced Header Options**: Sanitizers, prefixes, fallbacks, and composite keys from multiple headers
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/dgryski/go-rendezvous, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/pmezard/go-difflib, github.com/redis/go-redis/v9, github.com/stretchr/testify, github.com/uptrace/opentelemetry-go-extra/otelutil, github.com/uptrace/opentelemetry-go-extra/otelzap, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/server/main.go, main.go, pkg/api/admin_handler.go, pkg/api/api_test.go

## Setup and usage

- Installation: go get github.com/NVIDIA/go-ratelimit/pkg/ratelimit
- Quick Start: "github.com/NVIDIA/go-ratelimit/pkg/ratelimit"
- Quick Start: "github.com/redis/go-redis/v9"
- Quick Start: // Create Redis client
- Quick Start: rdb := redis.NewClient(&redis.Options{
- Quick Start: Addr: "localhost:6379",
- Quick Start: // Create rate limiter with default options
- Quick Start: options := ratelimit.DefaultOptions(rdb)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/go-ratelimit/blob/main/README.md
- README SHA: acb53ed8e1823a5d2949dc05ba9eaef96548c8e7
- Manifests: go.mod, Makefile
- Sampled source files: cmd/server/main.go, main.go, pkg/api/admin_handler.go, pkg/api/api_test.go
- Git tree state: captured
- Evidence fingerprint: 2246ef8b123902b324094109c7889f3db8c842fa12729c4749a1eafad7db40ba

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
