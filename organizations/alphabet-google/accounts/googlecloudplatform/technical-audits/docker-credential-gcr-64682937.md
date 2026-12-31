# GoogleCloudPlatform/docker-credential-gcr

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/docker-credential-gcr
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:20:26+00:00

## Project purpose

docker-credential-gcr is Google Container Registry's _standalone_, gcloud SDK-independent Docker credential helper. It allows for **v18.03+ Docker clients** to easily make authenticated requests to GCR's repositories (gcr.io, eu.gcr.io, etc.).

## Why this project is used

A Docker credential helper for GCR users

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/compute/metadata, github.com/docker/cli, github.com/docker/docker-credential-helpers, github.com/golang/mock, github.com/google/subcommands, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/pkg/errors, github.com/sirupsen/logrus, github.com/toqueteos/webbrowser, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, gotest.tools/v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, util/cmd/exec.go, auth/login.go, auth/login_integration_test.go

## Setup and usage

- Installation: Download latest release.
- Installation: go install github.com/GoogleCloudPlatform/docker-credential-gcr/v2@latest
- Configuration and Usage: * Configure the Docker CLI to use docker-credential-gcr as a credential helper for the default set of GCR registries:
- Configuration and Usage: docker-credential-gcr configure-docker
- Configuration and Usage: To speed up docker builds, you can instead configure a minimal set of registries:
- Configuration and Usage: docker-credential-gcr configure-docker --registries="gcr.io,us-west1-docker.pkg.dev,docker.europe-west3.rep.pkg.dev"
- Configuration and Usage: * Alternatively, use the manual configuration instructions below to configure your version of the Docker client.
- Configuration and Usage: * Log in to GCR (or don't! See the GCR Credentials section)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/docker-credential-gcr/blob/master/README.md
- README SHA: 6560f8026b69b91f8001680bc8c4e1f4981bc9e9
- Manifests: go.mod
- Sampled source files: main.go, util/cmd/exec.go, auth/login.go, auth/login_integration_test.go
- Git tree state: captured
- Evidence fingerprint: 78deb2711f869bc4513d789f7cd1b1417719bd3b721d6dd5c732a1afad2ec2bf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
