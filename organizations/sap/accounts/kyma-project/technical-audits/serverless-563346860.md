# kyma-project/serverless

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/serverless
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:42:26+00:00

## Project purpose

Serverless Operator allows deploying the Serverless component in the Kyma cluster in compatibility with Lifecycle Manager.

## Why this project is used

Serverless Operator allows deploying the Serverless component in the Kyma cluster in compatibility with Lifecycle Manager.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, JavaScript, Makefile, Python, Shell, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/asaskevich/govalidator, github.com/avast/retry-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudevents/sdk-go/v2, github.com/cloudflare/circl, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/emirpasic/gods, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/gobwas/glob, github.com/golang/groupcache, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/mux, github.com/gosuri/uitable, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/jbenet/go-context, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/kevinburke/ssh_config, github.com/kylelemons/godebug, github.com/kyma-project/manager-toolkit/installation/base, github.com/kyma-project/manager-toolkit/installation/chart, github.com/kyma-project/manager-toolkit/logging, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/peterbourgon/diskv, github.com/pjbgf/sha1cd, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rivo/uniseg, github.com/rubenv/sql-migrate
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: components/buildless-serverless/cmd/jobinit/main.go, components/buildless-serverless/cmd/main.go, components/operator/main.go, components/runtimes/nodejs26/sdk/index.js

## Setup and usage

- Installation in the k3d Cluster Using Make Targets: 1. Clone the project.
- Installation in the k3d Cluster Using Make Targets: git clone https://github.com/kyma-project/serverless.git && cd serverless/
- Installation in the k3d Cluster Using Make Targets: 2. Create a new k3d cluster and run Serverless from the main branch:
- Installation in the k3d Cluster Using Make Targets: > **NOTE:** To clean up the k3d cluster, use the make delete-k3d make target.
- Installation in the k3d Cluster Using Make Targets: > **NOTE:** If you have k3d already running, you can use the install-* targets to install Serverless in different flavors.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/serverless/blob/main/README.md
- README SHA: a702ae9e19848e4afe6c829ba0048bced78af057
- Manifests: go.mod, Makefile, hack/Makefile, components/buildless-serverless/Dockerfile, components/buildless-serverless/Makefile, components/operator/Dockerfile
- Sampled source files: components/buildless-serverless/cmd/jobinit/main.go, components/buildless-serverless/cmd/main.go, components/operator/main.go, components/runtimes/nodejs26/sdk/index.js
- Git tree state: captured
- Evidence fingerprint: 8e5cc8517ab1d466722aa96332a0e9b54bbfefe02f6e981ee77558a214094752

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
