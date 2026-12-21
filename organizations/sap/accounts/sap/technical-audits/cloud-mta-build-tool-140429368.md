# SAP/cloud-mta-build-tool

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-mta-build-tool
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T11:04:30+00:00

## Project purpose

Before using this package, make sure that you are familiar with the multi-target application concept and terminology. For background and detailed information, see the Multi-Target Application Model v.2.

## Why this project is used

Multi-Target Application (MTA) build tool for Cloud Applications https://sap.github.io/cloud-mta-build-tool

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, JavaScript, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: @mbt-binaries/darwin-arm64, @mbt-binaries/darwin-x64, @mbt-binaries/linux-arm64, @mbt-binaries/linux-x64, @mbt-binaries/win32-x64, github.com/CycloneDX/cyclonedx-go, github.com/SAP/cloud-mta, github.com/deckarep/golang-set, github.com/fsnotify/fsnotify, github.com/ghodss/yaml, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/kballard/go-shellquote, github.com/magiconair/properties, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mgutz/ansi, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pelletier/go-toml, github.com/pkg/errors, github.com/sirupsen/logrus, github.com/smallfish/simpleyaml, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, github.com/x-cray/logrus-prefixed-formatter, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/text, gopkg.in/ini.v1, gopkg.in/tomb.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/testdata/mta-sbom/golang/main.go, cmd/testdata/mta-sbom/nodejs/node-js/server.js, cmd/testdata/mta/node-js/server.js, index.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/cloud-mta-build-tool/blob/master/README.md
- README SHA: bdb5d918eb9f7d786ea9662759a4dbb8e834d454
- Manifests: go.mod, Makefile, package.json, npm-packages/mbt-darwin-arm64/package.json, npm-packages/mbt-darwin-x64/package.json, npm-packages/mbt-linux-arm64/package.json
- Sampled source files: cmd/testdata/mta-sbom/golang/main.go, cmd/testdata/mta-sbom/nodejs/node-js/server.js, cmd/testdata/mta/node-js/server.js, index.js
- Git tree state: captured
- Evidence fingerprint: 0da83f2781fef8204e88b8ec489cdc0b08245ac992e11c344c259402372da299

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
