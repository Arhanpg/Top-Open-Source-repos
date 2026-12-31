# Azure/acr-builder

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/acr-builder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:25:43+00:00

## Project purpose

ACR Builder is the backbone behind Azure Container Registry Tasks.

## Why this project is used

Azure Container Registry Build Runner

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: codespell, github.com/AdaLogics/go-fuzz-headers, github.com/Azure/azure-sdk-for-go, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/azure/auth, github.com/Azure/go-autorest/autorest/azure/cli, github.com/Azure/go-autorest/autorest/date, github.com/Azure/go-autorest/autorest/to, github.com/Azure/go-autorest/autorest/validation, github.com/Azure/go-autorest/logger, github.com/Azure/go-autorest/tracing, github.com/Masterminds/goutils, github.com/Masterminds/semver, github.com/Masterminds/sprig, github.com/cespare/xxhash/v2, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/containerd/typeurl/v2, github.com/cpuguy83/go-md2man/v2, github.com/dimchansky/utfbom, github.com/distribution/reference, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang-jwt/jwt/v4, github.com/google/go-cmp, github.com/google/uuid, github.com/huandu/xstrings, github.com/imdario/mergo, github.com/klauspost/compress, github.com/kr/text, github.com/mitchellh/copystructure, github.com/mitchellh/go-homedir, github.com/mitchellh/reflectwalk, github.com/moby/buildkit, github.com/moby/go-archive, github.com/moby/locker, github.com/moby/patternmatcher, github.com/moby/sys/sequential, github.com/moby/sys/symlink, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/urfave/cli, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/sync, golang.org/x/sys, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v2, gotest.tools/v3, oras.land/oras-go/v2
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/acb/main.go, cmd/acb/commands/download/download.go, cmd/acb/commands/exec/exec.go, cmd/acb/commands/getsecret/getsecret.go

## Setup and usage

- Usage: acb - run and build containers on Azure Container Registry
- Usage: acb [global options] command [command options] [arguments...]
- Usage: build build container images
- Usage: download download the specified context to a destination folder
- Usage: exec execute a task file
- Usage: render render the specified template
- Usage: scan scan a Dockerfile for dependencies
- Usage: version print the client and runtime versions

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/acr-builder/blob/main/README.md
- README SHA: 69d3575b4cfd08eab40444d19ed9ab0abf405976
- Manifests: Dockerfile, go.mod, Makefile, baseimages/docker-cli/Dockerfile, vendor/go.opentelemetry.io/otel/Makefile, vendor/go.opentelemetry.io/otel/requirements.txt
- Sampled source files: cmd/acb/main.go, cmd/acb/commands/download/download.go, cmd/acb/commands/exec/exec.go, cmd/acb/commands/getsecret/getsecret.go
- Git tree state: captured
- Evidence fingerprint: 96a1924e62509dc0ca6332f3bf3583c3bc0cd538a9e0d272a68b74d5a3179e2a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
