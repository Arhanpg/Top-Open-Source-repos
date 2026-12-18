# SAP/image-mapper

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/image-mapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:16:40+00:00

## Project purpose

This service can act as a Mutating Kubernetes Admission Webhook for pods, and allows to dynamically adjust the images used by the containers of a pod, according to configurable rules.

## Why this project is used

Kubernetes admission webhook to rewrite container images

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-task/slim-sprig/v3, github.com/google/go-cmp, github.com/google/pprof, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/sap/admission-webhook-runtime, github.com/spf13/afero, github.com/spf13/pflag, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, gopkg.in/inf.v0, k8s.io/api, k8s.io/apimachinery, k8s.io/klog/v2, k8s.io/utils, sigs.k8s.io/controller-runtime/tools/setup-envtest, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v7, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/webhook/main.go, cmd/webhook/config.go, .local/getcerts.sh, hack/tools.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/image-mapper/blob/main/README.md
- README SHA: e0748e22a04ceae1bccabfd33e137c1d247a95ee
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/webhook/main.go, cmd/webhook/config.go, .local/getcerts.sh, hack/tools.go
- Git tree state: captured
- Evidence fingerprint: aeb8587ffad4a1d0b6d0ad4e8fa4ab017444ca97e24cd812bb47aa2cbfe72de5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
