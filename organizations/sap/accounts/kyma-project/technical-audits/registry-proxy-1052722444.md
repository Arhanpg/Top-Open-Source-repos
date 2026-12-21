# kyma-project/registry-proxy

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/registry-proxy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:23:24+00:00

## Project purpose

The Registry Proxy module helps ensure security compliance for organizations with strict security policies, for which exposing an internal Docker registry to the public internet is not acceptable.

## Why this project is used

The Registry Proxy module helps ensure security compliance for organizations with strict security policies, for which exposing an internal Docker registry to the public internet is not acceptable.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile, Go Template, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/ProtonMail/go-crypto, github.com/antlr4-go/antlr/v4, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v7, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/gobwas/glob, github.com/golang/protobuf, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gosuri/uitable, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/kyma-project/manager-toolkit/installation/base, github.com/kyma-project/manager-toolkit/installation/chart, github.com/kyma-project/manager-toolkit/logging, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pandatix/go-abnf, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rubenv/sql-migrate, github.com/russross/blackfriday/v2, github.com/santhosh-tekuri/jsonschema/v6, github.com/shopspring/decimal, github.com/spf13/cast, github.com/spf13/cobra
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: components/connection/cmd/main.go, components/operator/cmd/main.go, components/registry-proxy/cmd/main.go, components/connection/internal/server/server.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/registry-proxy/blob/main/README.md
- README SHA: b44fdab2ac16b1cc1b27a60c706c131a315e3399
- Manifests: go.mod, Makefile, components/connection/Dockerfile, components/connection/Makefile, components/operator/Dockerfile, components/operator/Makefile
- Sampled source files: components/connection/cmd/main.go, components/operator/cmd/main.go, components/registry-proxy/cmd/main.go, components/connection/internal/server/server.go
- Git tree state: captured
- Evidence fingerprint: 45f48f2051cf08f4e2058c64981baf0298550a1acc6efb706bea44c60e27ae97

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
