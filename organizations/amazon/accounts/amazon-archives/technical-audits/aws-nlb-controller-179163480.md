# amazon-archives/aws-nlb-controller

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-nlb-controller
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:19:19+00:00

## Project purpose

The aws-nlb-controller creates and manages AWS Network Loadbalancer's as Kubernetes Custom Resources. This controller is built using the kubebuilder framework. For more information read their docs

## Why this project is used

Create and Manage AWS Network Load Balancers as Kubernetes objects.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/golang/mock, github.com/golang/protobuf, github.com/google/btree, github.com/google/go-cmp, github.com/google/martian, github.com/google/pprof, github.com/googleapis/gax-go/v2, go.opencensus.io, golang.org/x/build, golang.org/x/lint, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/api, google.golang.org/genproto, google.golang.org/grpc, honnef.co/go/tools
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/manager/main.go, pkg/apis/addtoscheme_networking_v1alpha1.go, pkg/apis/apis.go, pkg/apis/networking/group.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-nlb-controller/blob/master/README.md
- README SHA: e30d0420e640793bc7bcef0ccfec10316e19781c
- Manifests: Dockerfile, Makefile, vendor/cloud.google.com/go/go.mod, vendor/go.uber.org/atomic/Makefile, vendor/go.uber.org/multierr/Makefile, vendor/go.uber.org/zap/Makefile
- Sampled source files: cmd/manager/main.go, pkg/apis/addtoscheme_networking_v1alpha1.go, pkg/apis/apis.go, pkg/apis/networking/group.go
- Git tree state: captured
- Evidence fingerprint: 2e99c423cbd1cecf28652f682d2cb581f24704ad3fe4251a3dcdea88a860aeac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
