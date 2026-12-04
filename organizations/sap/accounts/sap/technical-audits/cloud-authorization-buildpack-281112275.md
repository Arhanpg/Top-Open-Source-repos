# SAP/cloud-authorization-buildpack

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloud-authorization-buildpack
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T13:05:45+00:00

## Project purpose

This repository is deprecated. Please migrate now.

## Why this project is used

You can use the content of this repository to leverage the Open Policy Agent (https://www.openpolicyagent.org/) for cloud foundry environments. If offers runtime support to make calls to the open policy server from a CF application and support to manage and distribute Open Policy Agent bundles.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Clean, Dockerfile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver, github.com/blang/semver, github.com/cenkalti/backoff/v4, github.com/cloudfoundry/libbuildpack, github.com/davecgh/go-spew, github.com/fsnotify/fsnotify, github.com/gabriel-vasile/mimetype, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/golang/mock, github.com/google/go-cmp, github.com/kr/text, github.com/leodido/go-urn, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pmezard/go-difflib, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/text, gopkg.in/check.v1, gopkg.in/tomb.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/supply/main.go, fixtures/node_with_buildpack/index.js, pkg/common/services/amsCredentials.go, pkg/common/services/log.go

## Setup and usage

- Usage: Reference the latest released buildpack from your manifest.yml or the -b flag:
- Usage: https://github.com/SAP/cloud-authorization-buildpack/releases/latest/download/opa_buildpack.zip
- Usage: Avoid referencing a branch of this repo directly; doing so:
- Usage: - adds a start-up dependency to buildpacks.cloudfoundry.org,
- Usage: - significantly increases staging time, and
- Usage: - may pull in unreleased breaking changes.
- Usage: > ❗ Add this buildpack as the **first** buildpack (see the fixture manifest.yml) — it is a supply buildpack and only contributes to the staging process. See also the CF docs about multi-buildpack usage.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/cloud-authorization-buildpack/blob/main/README.md
- README SHA: 56e21c2899e32f3436f0f1a60d5fa1dc502a86d6
- Manifests: go.mod, Makefile, fixtures/node_with_buildpack/package.json
- Sampled source files: cmd/supply/main.go, fixtures/node_with_buildpack/index.js, pkg/common/services/amsCredentials.go, pkg/common/services/log.go
- Git tree state: captured
- Evidence fingerprint: 940cd4d82f80714efdf80c8a17e3081abfc8ca92ae86650eb3aaa0d4657d88ab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
