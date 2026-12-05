# SAP/cloud-integration-delivery-orchestrator-srv

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-integration-delivery-orchestrator-srv
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:18:15+00:00

## Project purpose

Go backend service for SAP Cloud Integration multi-tenant delivery orchestration — provides the REST API, WebSocket push, and XSUAA authentication, compiled into the published Docker image.

## Why this project is used

Go backend service for SAP Cloud Integration multi-tenant delivery orchestration - provides REST API, WebSocket, and XSUAA authentication, compiled into the published Docker image.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: filippo.io/edwards25519, github.com/bradleyfalzon/ghinstallation/v2, github.com/bytedance/gopkg, github.com/bytedance/sonic, github.com/bytedance/sonic/loader, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/cloudfoundry-community/go-cfenv, github.com/cloudfoundry/go-cfclient/v3, github.com/cloudwego/base64x, github.com/codegangsta/inject, github.com/coder/websocket, github.com/davecgh/go-spew, github.com/decred/dcrd/dcrec/secp256k1/v4, github.com/felixge/httpsnoop, github.com/gabriel-vasile/mimetype, github.com/gin-contrib/sse, github.com/gin-contrib/zap, github.com/gin-gonic/gin, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-martini/martini, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/go-sql-driver/mysql, github.com/gobwas/glob, github.com/goccy/go-json, github.com/goccy/go-yaml, github.com/golang-jwt/jwt/v4, github.com/golang-jwt/jwt/v5, github.com/google/go-github/v88, github.com/google/go-github/v89, github.com/google/go-querystring, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/jinzhu/inflection, github.com/jinzhu/now, github.com/json-iterator/go, github.com/klauspost/cpuid/v2, github.com/leodido/go-urn, github.com/lestrrat-go/backoff/v2, github.com/lestrrat-go/blackmagic, github.com/lestrrat-go/httpcc, github.com/lestrrat-go/iter, github.com/lestrrat-go/jwx, github.com/lestrrat-go/option, github.com/martini-contrib/render, github.com/mattn/go-isatty, github.com/mattn/go-sqlite3, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/onsi/gomega, github.com/oxtoacart/bpool, github.com/pelletier/go-toml/v2, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/quic-go/qpack, github.com/quic-go/quic-go, github.com/stretchr/testify, github.com/twitchyliquid64/golang-asm, github.com/ugorji/go/codec, go.mongodb.org/mongo-driver/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/github.com/gin-gonic/gin/otelgin, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.uber.org/zap, golang.org/x/arch, golang.org/x/crypto, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3, gorm.io/datatypes, gorm.io/driver/mysql, gorm.io/driver/postgres, gorm.io/driver/sqlite, gorm.io/gorm
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/auth/config.go, pkg/auth/config_test.go, pkg/auth/middleware.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/cloud-integration-delivery-orchestrator-srv/blob/main/README.md
- README SHA: 31a27cceb6356f48af8de8864c0afab9c49510cd
- Manifests: go.mod, Makefile
- Sampled source files: main.go, pkg/auth/config.go, pkg/auth/config_test.go, pkg/auth/middleware.go
- Git tree state: captured
- Evidence fingerprint: f6a726138553d5861c0d31a56230014938a3819b05663b68d72dbcfe487fb49a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
