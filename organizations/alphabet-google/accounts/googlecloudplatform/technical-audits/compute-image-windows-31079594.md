# GoogleCloudPlatform/compute-image-windows

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/compute-image-windows
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:10:52+00:00

## Project purpose

This repository stores the collection of Windows packages installed on Google supported Compute Engine images.

## Why this project is used

Windows agents and scripts for Google Compute Engine images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Go, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/GoogleCloudPlatform/compute-image-tools/daisy, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hashicorp/packer-plugin-azure, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: certgen/certgen.go, googet/googet_build.sh, ssh/fetch_msi.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- The Windows agent has moved to https://github.com/GoogleCloudPlatform/guest-agent.: **Table of Contents**
- The Windows agent has moved to https://github.com/GoogleCloudPlatform/guest-agent.: * Windows Failover Cluster Support
- The Windows agent has moved to https://github.com/GoogleCloudPlatform/guest-agent.: * Packaging and Package Distribution

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/compute-image-windows/blob/master/README.md
- README SHA: a3e922efd4a58ddbd5cd5f5dbb0bedf5115b0822
- Manifests: go.mod
- Sampled source files: certgen/certgen.go, googet/googet_build.sh, ssh/fetch_msi.sh
- Git tree state: captured
- Evidence fingerprint: d142ad80c31539334a4f26b41136e13065cb8a65a19fd610cfb6c13319bbe0e4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
