# NVIDIA/infra-controller-rest

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/infra-controller-rest
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:10:31+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

NVIDIA Infra Controller - Hardware Lifecycle Management (REST API)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HTML, Shell, Makefile, Mustache, Python, Go Template, Dockerfile, PLpgSQL
- Frameworks/libraries: Unknown / not established
- Dependency names: connectrpc.com/connect, connectrpc.com/grpchealth, connectrpc.com/grpcreflect, connectrpc.com/otelconnect, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/DATA-DOG/go-sqlmock, github.com/Microsoft/go-winio, github.com/NVIDIA/infra-controller-rest/sdk/standard, github.com/Nerzal/gocloak/v13, github.com/PagerDuty/go-pagerduty, github.com/asaskevich/govalidator, github.com/avast/retry-go/v4, github.com/beorn7/perks, github.com/buger/jsonparser, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/containerd/platforms, github.com/coreos/go-semver, github.com/coreos/go-systemd/v22, github.com/cpuguy83/dockercfg, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/deckarep/golang-set/v2, github.com/dgryski/go-rendezvous, github.com/distribution/reference, github.com/docker/docker, github.com/docker/go-connections, github.com/docker/go-units, github.com/ebitengine/purego, github.com/emicklei/go-restful/v3, github.com/facebookgo/clock, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/getsentry/sentry-go, github.com/getsentry/sentry-go/zerolog, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-ozzo/ozzo-validation/v4, github.com/go-resty/resty/v2, github.com/go-viper/mapstructure/v2, github.com/gogo/googleapis, github.com/gogo/protobuf, github.com/gogo/status, github.com/golang-jwt/jwt/v5, github.com/golang/mock, github.com/golang/protobuf, github.com/golang/snappy, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-querystring, github.com/google/uuid, github.com/gorilla/mux, github.com/grpc-ecosystem/go-grpc-middleware, github.com/grpc-ecosystem/go-grpc-middleware/v2, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-multierror, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/go-rootcerts, github.com/hashicorp/go-secure-stdlib/parseutil, github.com/hashicorp/go-secure-stdlib/strutil, github.com/hashicorp/go-sockaddr, github.com/hashicorp/hcl, github.com/hashicorp/vault/api, github.com/inconshreveable/mousetrap, github.com/jackc/pgerrcode, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/jinzhu/inflection, github.com/jmoiron/sqlx, github.com/joho/godotenv, github.com/josharian/intern, github.com/json-iterator/go, github.com/klauspost/compress, github.com/klauspost/connect-compress/v2, github.com/labstack/echo-contrib, github.com/labstack/echo/v4, github.com/labstack/gommon, github.com/lib/pq, github.com/lufia/plan9stats, github.com/magiconair/properties, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/metal-stack/v, github.com/mitchellh/go-homedir
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: api/cmd/api/main.go, cert-manager/cmd/credsmgr/main.go, cli/cmd/cli/main.go, db/cmd/migrations/main.go

## Setup and usage

- Usage: Once installed, TruffleHog automatically scans your changes on every git commit and git push.
- Usage: To manually run the scan on all files:
- Usage: ❯ make pre-commit-run
- Usage: pre-commit run --all-files
- Usage: [INFO] Initializing environment for https://github.com/trufflesecurity/trufflehog.
- Usage: TruffleHog Secret Scan...................................................Passed

## Limitations and caveats

- Core Compatibility Matrix: | NICo REST Version | NICo Core Version |
- Core Compatibility Matrix: |------------------|------------------|
- Core Compatibility Matrix: Versions older than v1.3.0 are no longer supported.

## Evidence and provenance

- README: https://github.com/NVIDIA/infra-controller-rest/blob/main/README.md
- README SHA: fa3e34be2c48468ff482038e46191e25646df9b4
- Manifests: go.mod, Makefile, flow/Dockerfile, flow/Makefile, nvswitch-manager/Makefile, powershelf-manager/Dockerfile
- Sampled source files: api/cmd/api/main.go, cert-manager/cmd/credsmgr/main.go, cli/cmd/cli/main.go, db/cmd/migrations/main.go
- Git tree state: captured
- Evidence fingerprint: 9825b85717388d5efbcafeac8cd363307f1b002921becdacf1ed25b5e215c32e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
