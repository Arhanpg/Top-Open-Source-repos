# NVIDIA/k8s-driver-manager

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/k8s-driver-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:41:09+00:00

## Project purpose

The NVIDIA Driver Manager is a Kubernetes component which assist in seamless upgrades of NVIDIA Driver on each node of the cluster. This component ensure that all pre-requisites are met before driver upgrades can be performed using NVIDIA GPU Driver. Following are the actions performed by this component when upgrade is required.

## Why this project is used

The NVIDIA Driver Manager is a Kubernetes component which assist in seamless upgrades of NVIDIA Driver on each node of the cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/go-ansiterm, github.com/MakeNowJust/heredoc, github.com/NVIDIA/go-nvlib, github.com/blang/semver/v4, github.com/chai2010/gettext-go, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/exponent-io/jsonpath, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/golang/groupcache, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-licenses/v2, github.com/google/licenseclassifier/v2, github.com/google/uuid, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/liggitt/tabwriter, github.com/matryer/moq, github.com/mitchellh/go-wordwrap, github.com/moby/sys/mount, github.com/moby/sys/mountinfo, github.com/moby/term, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/monochromegane/go-gitignore, github.com/munnerz/goautoneg, github.com/otiai10/copy, github.com/peterbourgon/diskv, github.com/russross/blackfriday/v2, github.com/sergi/go-diff, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/urfave/cli/v2, github.com/x448/float16, github.com/xlab/treeprint, github.com/xrash/smetrics, go.opencensus.io, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apimachinery, k8s.io/cli-runtime, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubectl, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/kustomize/api, sigs.k8s.io/kustomize/kyaml, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/driver-manager/main.go, cmd/vfio-manage/main.go, cmd/driver-manager/main_test.go, cmd/driver-manager/messages.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/k8s-driver-manager/blob/main/README.md
- README SHA: 64fd3d6f03f7d880e8d6834799bf139c6ef3a8e5
- Manifests: go.mod, Makefile, deployments/container/Makefile, deployments/devel/Dockerfile, deployments/devel/go.mod, deployments/devel/Makefile
- Sampled source files: cmd/driver-manager/main.go, cmd/vfio-manage/main.go, cmd/driver-manager/main_test.go, cmd/driver-manager/messages.go
- Git tree state: captured
- Evidence fingerprint: 751a046b62c8040427e010397824349b331237b75f64f29e4cd3a023b94567f1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
