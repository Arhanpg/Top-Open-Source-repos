# GoogleCloudPlatform/deploystack-nosql-client-server

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/deploystack-nosql-client-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:12:07+00:00

## Project purpose

This stack creates two Compute Engine Instances, installs MongoDB on one, and an API that acts as a client for the database on the other. It connects them together and sets up firewall rules to expose the API content publically.

## Why this project is used

A terraform solution that will create 2 VMS and a firewall rule, connect them all, to serve up a API powered by mongo.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, JavaScript, CSS, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/charmbracelet/lipgloss, github.com/charmbracelet/log, github.com/davecgh/go-spew, github.com/felixge/httpsnoop, github.com/go-logfmt/logfmt, github.com/golang/snappy, github.com/gorilla/handlers, github.com/gorilla/mux, github.com/klauspost/compress, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/montanaflynn/stats, github.com/muesli/reflow, github.com/muesli/termenv, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/rivo/uniseg, github.com/stretchr/testify, github.com/xdg-go/pbkdf2, github.com/xdg-go/scram, github.com/xdg-go/stringprep, github.com/youmark/pkcs8, go.mongodb.org/mongo-driver, golang.org/x/crypto, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/client/main.go, .deploystack/scripts/postinstall.sh, code/client/main_test.go, code/client/model.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/deploystack-nosql-client-server/blob/main/README.md
- README SHA: a51b6fd19ad89c6a720089985f91b45a3fea5a8d
- Manifests: code/client/go.mod
- Sampled source files: code/client/main.go, .deploystack/scripts/postinstall.sh, code/client/main_test.go, code/client/model.go
- Git tree state: captured
- Evidence fingerprint: c4f3d8f973330b7aff55ebd80df9413a9d93d3f459dc458adbf223c764cf4189

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
