# NVIDIA/k8s-device-plugin

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/k8s-device-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:39:40+00:00

## Project purpose

The NVIDIA device plugin for Kubernetes is a Daemonset that allows you to automatically:

## Why this project is used

NVIDIA device plugin for Kubernetes

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Mustache, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cyphar.com/go-pathrs, dario.cat/mergo, filippo.io/edwards25519, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/NVIDIA/go-gpuallocator, github.com/NVIDIA/go-nvlib, github.com/NVIDIA/go-nvml, github.com/NVIDIA/nvidia-container-toolkit, github.com/ProtonMail/go-crypto, github.com/asaskevich/govalidator, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/boombuler/barcode, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/cpuguy83/go-md2man/v2, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/dylibso/observe-sdk/go, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/extism/go-sdk, github.com/fatih/color, github.com/fatih/structs, github.com/fluxcd/cli-utils, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/ghodss/yaml, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-sql-driver/mysql, github.com/go-task/slim-sprig/v3, github.com/go-viper/mapstructure/v2, github.com/gobwas/glob, github.com/gofrs/flock, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/gonvenience/bunt, github.com/gonvenience/neat, github.com/gonvenience/term, github.com/gonvenience/text, github.com/gonvenience/wrap, github.com/gonvenience/ytbx, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-licenses/v2, github.com/google/licenseclassifier/v2, github.com/google/pprof, github.com/google/renameio, github.com/google/uuid, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/gruntwork-io/go-commons, github.com/gruntwork-io/terratest, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/homeport/dyff, github.com/huandu/xstrings, github.com/ianlancetaylor/demangle, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/knadh/koanf/maps, github.com/knadh/koanf/providers/file, github.com/knadh/koanf/providers/posflag, github.com/knadh/koanf/providers/structs, github.com/knadh/koanf/v2, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/losisin/helm-values-schema-json/v2, github.com/lucasb-eyer/go-colorful, github.com/matryer/moq, github.com/mattn/go-ciede2000, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mattn/go-zglob, github.com/mitchellh/copystructure, github.com/mitchellh/go-homedir, github.com/mitchellh/go-ps, github.com/mitchellh/go-wordwrap, github.com/mitchellh/hashstructure, github.com/mitchellh/reflectwalk, github.com/mittwald/go-helm-client, github.com/moby/spdystream, github.com/moby/sys/devices, github.com/moby/sys/mountinfo, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/config-manager/main.go, cmd/gpu-feature-discovery/main.go, cmd/mps-control-daemon/main.go, cmd/nvidia-device-plugin/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Limitations: - Health checks are not supported on GPUs of the Maxwell architecture or older. The
- Known Limitations: plugin still advertises these GPUs to the kubelet, but does not monitor their
- Known Limitations: - Ignoring an XID does not guarantee that it cannot mark a GPU unhealthy, and
- Known Limitations: setting DP_DISABLE_HEALTHCHECKS is discouraged. The driver reports a single
- Known Limitations: recovery action for the whole GPU and does not record which XID caused it. If
- Known Limitations: an ignored XID leaves a recovery action in place, the plugin sees that action
- Known Limitations: the next time it reads the GPU: at startup, after an XID that is not ignored,
- Known Limitations: or during the short period that follows such an XID. The GPU is then marked

## Evidence and provenance

- README: https://github.com/NVIDIA/k8s-device-plugin/blob/main/README.md
- README SHA: 260d98d4315d760510018f7e9df0308a58f4a4d6
- Manifests: go.mod, Makefile, tests/go.mod, deployments/container/Dockerfile, deployments/container/Makefile, deployments/devel/go.mod
- Sampled source files: cmd/config-manager/main.go, cmd/gpu-feature-discovery/main.go, cmd/mps-control-daemon/main.go, cmd/nvidia-device-plugin/main.go
- Git tree state: captured
- Evidence fingerprint: 6b4979ef378d154403c79aff08d0cc31d8c331e54a850f3d6e66c6c468287bb0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
