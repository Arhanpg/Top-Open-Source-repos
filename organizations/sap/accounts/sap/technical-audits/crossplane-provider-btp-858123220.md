# SAP/crossplane-provider-btp

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/crossplane-provider-btp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:25:12+00:00

## Project purpose

**crossplane-provider-btp** is a Crossplane provider that handles the orchestration of account *(e.g. Subaccount, Entitlements, ServiceInstances...)* related resources on SAP Business Technology Platform:

## Why this project is used

Crossplane provider for SAP BTP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Go Template, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, dario.cat/mergo, github.com/Microsoft/go-winio, github.com/SAP/terraform-provider-btp, github.com/SAP/xp-clifford, github.com/agext/levenshtein, github.com/alecthomas/chroma/v2, github.com/alecthomas/kingpin/v2, github.com/alecthomas/units, github.com/antchfx/htmlquery, github.com/antchfx/xpath, github.com/apparentlymart/go-textseg/v15, github.com/atotto/clipboard, github.com/aymanbagabas/go-osc52/v2, github.com/aymerick/douceur, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/catppuccin/go, github.com/cespare/xxhash/v2, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/colorprofile, github.com/charmbracelet/glamour, github.com/charmbracelet/huh, github.com/charmbracelet/lipgloss, github.com/charmbracelet/log, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/exp/slice, github.com/charmbracelet/x/exp/strings, github.com/charmbracelet/x/term, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/cloudfoundry/go-cfclient/v3, github.com/codegangsta/inject, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/coreos/go-oidc/v3, github.com/crossplane-contrib/xp-testing, github.com/crossplane/crossplane-runtime/v2, github.com/crossplane/crossplane-tools, github.com/crossplane/crossplane/apis/v2, github.com/crossplane/upjet/v2, github.com/danieljoos/wincred, github.com/dave/jennifer, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/dlclark/regexp2, github.com/dlclark/regexp2/v2, github.com/docker/go-connections, github.com/docker/go-units, github.com/dustin/go-humanize, github.com/emicklei/go-restful/v3, github.com/erikgeiser/coninput, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fatih/camelcase, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/getkin/kin-openapi, github.com/go-jose/go-jose/v4, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-martini/martini, github.com/go-openapi/analysis, github.com/go-openapi/errors, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/loads, github.com/go-openapi/runtime, github.com/go-openapi/runtime/server-middleware, github.com/go-openapi/spec, github.com/go-openapi/strfmt, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-openapi/validate, github.com/go-viper/mapstructure/v2, github.com/gobuffalo/flect, github.com/godbus/dbus/v5, github.com/golang-jwt/jwt/v5, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-containerregistry
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/exporter/main.go, cmd/generator/main.go, cmd/provider/main.go, cmd/exporter/btpcli/btp.go

## Setup and usage

- 📊 Installation: To install this provider in a kubernetes cluster running crossplane, you can use the provider custom resource, replacing the placeholder with the current version of this provider:
- 📊 Installation: apiVersion: pkg.crossplane.io/v1
- 📊 Installation: package: ghcr.io/sap/crossplane-provider-btp/crossplane/provider-btp:
- 📊 Installation: Crossplane will take care to create a deployment for this provider. Once it becomes healthy, you can configure your provider using proper credentials and start orchestrating :rocket:.

## Limitations and caveats

- 🔒 Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/crossplane-provider-btp/blob/main/README.md
- README SHA: e04da026e9094bf4f2d62c0d96fdcbf4f3d14360
- Manifests: go.mod, Makefile, .devcontainer/Dockerfile, cluster/images/provider-btp/Dockerfile, cluster/images/provider-btp/Makefile, internal/openapi_clients/btp-xsuaa-service-api-go/Makefile
- Sampled source files: cmd/exporter/main.go, cmd/generator/main.go, cmd/provider/main.go, cmd/exporter/btpcli/btp.go
- Git tree state: captured
- Evidence fingerprint: 105dd57fde74b78bc107964f6ac65a0ad04bb52fb7d182138e5a795227f80385

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
