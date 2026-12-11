# SAP/crossplane-provider-cloudfoundry

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/crossplane-provider-cloudfoundry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:28:16+00:00

## Project purpose

> **Manage Cloud Foundry resources the GitOps way** — declarative, version-controlled, and reconciled continuously by Crossplane.

## Why this project is used

Crossplane Provider for Cloud Foundry

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Nix, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Microsoft/go-winio, github.com/SAP/xp-clifford, github.com/alecthomas/chroma/v2, github.com/alecthomas/kingpin/v2, github.com/alecthomas/units, github.com/atotto/clipboard, github.com/aymanbagabas/go-osc52/v2, github.com/aymerick/douceur, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/catppuccin/go, github.com/cespare/xxhash/v2, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/colorprofile, github.com/charmbracelet/glamour, github.com/charmbracelet/huh, github.com/charmbracelet/lipgloss, github.com/charmbracelet/log, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/exp/slice, github.com/charmbracelet/x/exp/strings, github.com/charmbracelet/x/term, github.com/cloudfoundry/go-cfclient/v3, github.com/codegangsta/inject, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/crossplane-contrib/xp-testing, github.com/crossplane/crossplane-runtime/v2, github.com/crossplane/crossplane-tools, github.com/crossplane/crossplane/apis/v2, github.com/dave/jennifer, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/dlclark/regexp2, github.com/docker/cli, github.com/docker/docker-credential-helpers, github.com/docker/go-connections, github.com/docker/go-units, github.com/dustin/go-humanize, github.com/emicklei/go-restful/v3, github.com/erikgeiser/coninput, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logfmt/logfmt, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-martini/martini, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-viper/mapstructure/v2, github.com/gobuffalo/flect, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/uuid, github.com/gorilla/css, github.com/gorilla/websocket, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/klauspost/compress, github.com/lucasb-eyer/go-colorful, github.com/martini-contrib/render, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/microcosm-cc/bluemonday, github.com/mitchellh/hashstructure/v2, github.com/moby/docker-image-spec, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/spdystream, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/reflow, github.com/muesli/termenv, github.com/munnerz/goautoneg, github.com/nsf/jsondiff, github.com/opencontainers/go-digest
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/exporter/main.go, cmd/provider/main.go, cmd/exporter/cf/app/app.go, cmd/exporter/cf/app/convert.go

## Setup and usage

- 📦 Installation: > ⚠️ **Crossplane v2 is not yet supported but coming soon.** Please use **Crossplane v1** for now.
- 📦 Installation: To install the provider into a Kubernetes cluster running Crossplane, apply the following resource — replacing with the latest release:
- 📦 Installation: apiVersion: pkg.crossplane.io/v1
- 📦 Installation: name: provider-cloudfoundry
- 📦 Installation: package: ghcr.io/sap/crossplane-provider-cloudfoundry/crossplane/provider-cloudfoundry:
- 📦 Installation: Crossplane will create a deployment for the provider. Once it's healthy, configure your credentials and start orchestrating. 🚀

## Limitations and caveats

- 🔒 Security: If you discover a potential security vulnerability, please follow our security policy — **do not open a public GitHub issue** for security concerns.

## Evidence and provenance

- README: https://github.com/SAP/crossplane-provider-cloudfoundry/blob/main/README.md
- README SHA: 99bf8a18b47f1a60ad3efde0475f4063fbc2aada
- Manifests: go.mod, Makefile, cluster/images/provider-cloudfoundry/Dockerfile, cluster/images/provider-cloudfoundry/Makefile
- Sampled source files: cmd/exporter/main.go, cmd/provider/main.go, cmd/exporter/cf/app/app.go, cmd/exporter/cf/app/convert.go
- Git tree state: captured
- Evidence fingerprint: 90d3ac54bc9f3454614fea8c156fbae83ef4aa97ec58350a469fb0b2f61c09bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
