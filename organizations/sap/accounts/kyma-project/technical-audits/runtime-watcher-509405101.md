# kyma-project/runtime-watcher

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/runtime-watcher
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:22:29+00:00

## Project purpose

Runtime Watcher is mostly a validation webhook deployed by Lifecycle Manager in a Kyma cluster. It watches changes in the resources, configured by Watcher custom resources (CRs) in Kyma Control Plane (KCP).

## Why this project is used

Runtime Watcher is mostly a validation webhook deployed by Lifecycle Manager in a Kyma cluster. It watches changes in the resources, configured by Watcher custom resources (CRs) in Kyma Control Plane (KCP).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/json-iterator/go, github.com/kyma-project/runtime-watcher/listener, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sethgrid/pester, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/protobuf, gopkg.in/inf.v0, k8s.io/api, k8s.io/apimachinery, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, retract, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: runtime-watcher/main.go, listener/pkg/metrics/metrics.go, listener/pkg/v2/certificate/parse_certificate.go, listener/pkg/v2/certificate/parse_certificate_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/runtime-watcher/blob/main/README.md
- README SHA: 3ead284a60ee79c8e538466098a106f17d65d3be
- Manifests: Makefile, listener/go.mod, listener/Makefile, runtime-watcher/Dockerfile, runtime-watcher/go.mod, runtime-watcher/Makefile
- Sampled source files: runtime-watcher/main.go, listener/pkg/metrics/metrics.go, listener/pkg/v2/certificate/parse_certificate.go, listener/pkg/v2/certificate/parse_certificate_test.go
- Git tree state: captured
- Evidence fingerprint: dc04066302276389c083ce7ed277360fb1918197542533b7be4c2e2399c93429

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
