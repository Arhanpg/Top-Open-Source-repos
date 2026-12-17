# GoogleCloudPlatform/application-integration-management-toolkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/application-integration-management-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:55:14+00:00

## Project purpose

This is a tool to interact with Application Integration APIs and Connector APIs. The tool lets you manage (Create,Get, List, Update, Delete, Export and Import) Integration entities like integrations, authConfigs etc.

## Why this project is used

This tool lets  you interact with Application Integration, Integration Connectors or Apigee Integration/Connector APIs. The tool lets you manage (create, del, get, list) integrations, connections etc.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/kms, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/secretmanager, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/cpuguy83/go-md2man/v2, github.com/decred/dcrd/dcrec/secp256k1/v4, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/goccy/go-json, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/inconshreveable/mousetrap, github.com/lestrrat-go/blackmagic, github.com/lestrrat-go/httpcc, github.com/lestrrat-go/httprc, github.com/lestrrat-go/iter, github.com/lestrrat-go/jwx/v2, github.com/lestrrat-go/option, github.com/planetscale/vtprotobuf, github.com/russross/blackfriday/v2, github.com/segmentio/asm, github.com/spf13/pflag, github.com/spiffe/go-spiffe/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, internal/apiclient, internal/client, internal/clilog, internal/cloudkms, internal/cmd, internal/secmgr
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/integrationcli/integrationcli.go, internal/cmd/authconfigs/authconfigs.go, internal/cmd/authconfigs/create.go, internal/cmd/authconfigs/delete.go

## Setup and usage

- Installation: integrationcli is a binary and you can download the appropriate one for your platform from here
- Installation: NOTE: Supported platforms are:
- Installation: Run this script to download & install the latest version (on Linux or Darwin)
- Installation: curl -L https://raw.githubusercontent.com/GoogleCloudPlatform/application-integration-management-toolkit/main/downloadLatest.sh | sh -

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/application-integration-management-toolkit/blob/main/README.md
- README SHA: 5337301f83f959c47f23d496476a3d0ed0f084aa
- Manifests: Dockerfile, go.mod, .devcontainer/Dockerfile, internal/apiclient/go.mod, internal/client/go.mod, internal/clilog/go.mod
- Sampled source files: cmd/integrationcli/integrationcli.go, internal/cmd/authconfigs/authconfigs.go, internal/cmd/authconfigs/create.go, internal/cmd/authconfigs/delete.go
- Git tree state: captured
- Evidence fingerprint: 7903b7252336c68af6b9721dfd6ebb049f3be0dce04b722b0eeb12db0aa7e3f1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
