# NVIDIA/dcgm-exporter

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/dcgm-exporter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:30:25+00:00

## Project purpose

**NVIDIA hardware telemetry for Prometheus.**

## Why this project is used

NVIDIA hardware telemetry for Prometheus.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Starlark, Mustache, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/AdaLogics/go-fuzz-headers, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/NVIDIA/go-dcgm, github.com/NVIDIA/go-nvml, github.com/ProtonMail/go-crypto, github.com/asaskevich/govalidator, github.com/avast/retry-go/v4, github.com/beorn7/perks, github.com/bits-and-blooms/bitset, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/clipperhouse/uax29/v2, github.com/cloudflare/circl, github.com/containerd/cgroups/v3, github.com/coreos/go-systemd/v22, github.com/cpuguy83/go-md2man/v2, github.com/creack/pty, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/dlclark/regexp2, github.com/docker/docker-credential-helpers, github.com/docker/go-events, github.com/dylibso/observe-sdk/go, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/extism/go-sdk, github.com/fatih/color, github.com/fluxcd/cli-utils, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gkampitakis/go-snaps, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-openapi/testify/enable/yaml/v2, github.com/go-sql-driver/mysql, github.com/go-task/slim-sprig/v3, github.com/gobwas/glob, github.com/gofrs/flock, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/mux, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/hashicorp/golang-lru/arc/v2, github.com/huandu/xstrings, github.com/ianlancetaylor/demangle, github.com/inconshreveable/mousetrap, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mattn/go-sqlite3, github.com/mdlayher/socket, github.com/mdlayher/vsock, github.com/miekg/dns, github.com/mitchellh/copystructure, github.com/mitchellh/go-wordwrap, github.com/mitchellh/reflectwalk, github.com/mittwald/go-helm-client, github.com/moby/spdystream, github.com/moby/sys/userns, github.com/moby/term, github.com/modern-go/concurrent
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/dcgm-exporter/main.go, cmd/e2e/main.go, hack/version_tool/cli.py, cmd/dcgm-exporter/main_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Version compatibility: Run DCGM Exporter with the DCGM version paired with that exporter release.
- Version compatibility: See Version Compatibility
- Version compatibility: for supported package and remote-connection combinations.

## Evidence and provenance

- README: https://github.com/NVIDIA/dcgm-exporter/blob/main/README.md
- README SHA: 35db940e59e294f338ea3bf22cc7672f81080f5c
- Manifests: go.mod, .devcontainer/Dockerfile, docker/Dockerfile
- Sampled source files: cmd/dcgm-exporter/main.go, cmd/e2e/main.go, hack/version_tool/cli.py, cmd/dcgm-exporter/main_test.go
- Git tree state: captured
- Evidence fingerprint: b66426a3d083b39474db6be237b822fefd87b9a8dd0e9aef918f496b43b90305

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
