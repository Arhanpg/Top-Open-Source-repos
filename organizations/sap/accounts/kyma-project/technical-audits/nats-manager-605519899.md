# kyma-project/nats-manager

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/nats-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:16:23+00:00

## Project purpose

Manages the lifecycle of a NATS JetStream deployment.

## Why this project is used

Manages the lifecycle of a NATS JetStream deployment.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Go Template, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/antithesishq/antithesis-sdk-go, github.com/asaskevich/govalidator, github.com/avast/retry-go/v3, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/chigopher/pathlib, github.com/containerd/containerd, github.com/containerd/errdefs, github.com/containerd/log, github.com/containerd/platforms, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/dustin/go-humanize, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-viper/mapstructure/v2, github.com/gobwas/glob, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-tpm, github.com/google/uuid, github.com/gosuri/uitable, github.com/gregjones/httpcache, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/iancoleman/strcase, github.com/inconshreveable/mousetrap, github.com/jinzhu/copier, github.com/jmoiron/sqlx, github.com/josharian/intern, github.com/json-iterator/go, github.com/kelseyhightower/envconfig, github.com/klauspost/compress, github.com/kylelemons/godebug, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mailru/easyjson, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/minio/highwayhash, github.com/mitchellh/copystructure, github.com/mitchellh/go-homedir, github.com/mitchellh/go-wordwrap, github.com/mitchellh/mapstructure, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/nats-io/jwt/v2, github.com/nats-io/nats-server/v2, github.com/nats-io/nats.go, github.com/nats-io/nkeys, github.com/nats-io/nuid, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml/v2, github.com/peterbourgon/diskv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rs/zerolog, github.com/rubenv/sql-migrate, github.com/russross/blackfriday/v2, github.com/sagikazarmark/locafero, github.com/santhosh-tekuri/jsonschema/v6, github.com/shopspring/decimal, github.com/sirupsen/logrus
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/env/config.go, pkg/env/config_test.go, pkg/events/events.go

## Setup and usage

- Installation: 1. To install the latest version of the NATS manager in your cluster, run:
- Installation: kubectl apply -f https://github.com/kyma-project/nats-manager/releases/latest/download/nats-manager.yaml
- Installation: 2. To install the latest version of the default NATS CR in your cluster, run:
- Installation: kubectl apply -f https://github.com/kyma-project/nats-manager/releases/latest/download/nats-default-cr.yaml

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/nats-manager/blob/main/README.md
- README SHA: abd460e691546fe63e814f6df64a8bf3a1f0fefe
- Manifests: Dockerfile, go.mod, Makefile, hack/ci/Makefile
- Sampled source files: cmd/main.go, pkg/env/config.go, pkg/env/config_test.go, pkg/events/events.go
- Git tree state: captured
- Evidence fingerprint: 353de3788c62990ba9c2e2d9bb6715e6ea8eb44ac587554aaaeadca8b257465a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
