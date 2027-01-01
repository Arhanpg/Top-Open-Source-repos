# GoogleCloudPlatform/extproc-icap

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/extproc-icap
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:44:40+00:00

## Project purpose

This project provides a way to integrate Envoy's External Processing (extproc) feature with an Internet Content Adaptation Protocol (ICAP) server. It allows both for inspecting request headers and body and response headers and body. Common use cases are virus/malware scanning or Data Loss Protection.

## Why this project is used

Envoy extproc / Google Cloud Service Extension ICAP processor

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/Microsoft/go-winio, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/containerd/log, github.com/containerd/platforms, github.com/cpuguy83/dockercfg, github.com/distribution/reference, github.com/docker/go-connections, github.com/docker/go-units, github.com/ebitengine/purego, github.com/egirna/icap, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/jellydator/ttlcache/v3, github.com/klauspost/compress, github.com/lufia/plan9stats, github.com/magiconair/properties, github.com/moby/docker-image-spec, github.com/moby/go-archive, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/patternmatcher, github.com/moby/sys/sequential, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/moby/term, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/planetscale/vtprotobuf, github.com/power-devops/perfstat, github.com/rosmo/icap-client, github.com/shirou/gopsutil/v4, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/testcontainers/testcontainers-go, github.com/tklauser/go-sysconf, github.com/tklauser/numcpus, github.com/yusufpapurcu/wmi, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, google.golang.org/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/icapprocessor/main.go, cmd/icaptestserver/main.go, cmd/icapprocessor/main_test.go, pkg/utils/callout_utils.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: Eligibility for the Google Open Source Software Vulnerability Rewards Program is
- Security: determined by the Google Open Source Software Vulnerability Reward Program Rules.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/extproc-icap/blob/main/README.md
- README SHA: b834194708758cef9c9b6229117f6a4a46bfddbb
- Manifests: Dockerfile, go.mod, cmd/icaptestserver/Dockerfile
- Sampled source files: cmd/icapprocessor/main.go, cmd/icaptestserver/main.go, cmd/icapprocessor/main_test.go, pkg/utils/callout_utils.go
- Git tree state: captured
- Evidence fingerprint: 8fa1faf95e3de92354ef011983444f9aed7a466417ed8e0d23154d8101399729

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
