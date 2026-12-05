# SAP/cloud-mta-build-tool

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-mta-build-tool
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:04:10+00:00

## Project purpose

Before using this package, make sure that you are familiar with the multi-target application concept and terminology. For background and detailed information, see the Multi-Target Application Model v.2.

## Why this project is used

Multi-Target Application (MTA) build tool for Cloud Applications https://sap.github.io/cloud-mta-build-tool

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, JavaScript, Makefile, Shell, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: @sap/grunt-sapui5-bestpractice-build, axios, github.com/CycloneDX/cyclonedx-go, github.com/SAP/cloud-mta, github.com/deckarep/golang-set, github.com/fsnotify/fsnotify, github.com/ghodss/yaml, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/kballard/go-shellquote, github.com/magiconair/properties, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mgutz/ansi, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pelletier/go-toml, github.com/pkg/errors, github.com/sirupsen/logrus, github.com/smallfish/simpleyaml, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, github.com/x-cray/logrus-prefixed-formatter, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/text, gopkg.in/ini.v1, gopkg.in/tomb.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, mongodb, my-app, tar, unzip-stream
- Build/package tools: Go module manifest, npm-compatible manifest, Maven project manifest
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
- Manifests: go.mod, Makefile, package.json, cmd/testdata/mta/package.json, integration/testdata/maven/pom.xml, integration/testdata/node/package.json
- Sampled source files: cmd/testdata/mta-sbom/golang/main.go, cmd/testdata/mta-sbom/nodejs/node-js/server.js, cmd/testdata/mta/node-js/server.js, index.js
- Git tree state: captured
- Evidence fingerprint: 3feb5aad6cd898d137d752a56f3761444ef64435ed22e0fc47bb3305364c0c8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
