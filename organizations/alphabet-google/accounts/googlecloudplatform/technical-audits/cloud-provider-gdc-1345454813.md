# GoogleCloudPlatform/cloud-provider-gdc

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-provider-gdc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:14:04+00:00

## Project purpose

This repository implements the cloud provider interface for Google Distributed Cloud (GDC). It provides components for Kubernetes clusters running on GDC.

## Why this project is used

This repository implements the cloud provider interface for Google Distributed Cloud (GDC). It provides components for Kubernetes clusters running on GDC.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/NYTimes/gziphandler, github.com/antlr4-go/antlr/v4, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/conventionalcommit/commitlint, github.com/conventionalcommit/syntax, github.com/coreos/go-semver, github.com/coreos/go-systemd/v22, github.com/cpuguy83/go-md2man/v2, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang-jwt/jwt/v5, github.com/golang/protobuf, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/uuid, github.com/googlecloudplatform/google-distributed-cloud-apis, github.com/gosuri/uitable, github.com/gregjones/httpcache, github.com/grpc-ecosystem/go-grpc-prometheus, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/klauspost/compress, github.com/kylelemons/godebug, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/gdch-cloud-controller-manager/main.go, integration/cmd/token-helper/main.go, gdc/pkg/auth/config.go, gdc/pkg/auth/jwt.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-provider-gdc/blob/main/README.md
- README SHA: c209cc43d32ea394094422093ff4fd60d4a333d7
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/gdch-cloud-controller-manager/main.go, integration/cmd/token-helper/main.go, gdc/pkg/auth/config.go, gdc/pkg/auth/jwt.go
- Git tree state: captured
- Evidence fingerprint: 6d81d113920909b74f777e8d5fe4c6b36914c633235a29e3b69595353fabb915

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
