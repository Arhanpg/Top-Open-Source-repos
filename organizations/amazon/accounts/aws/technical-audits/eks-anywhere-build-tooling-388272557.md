# aws/eks-anywhere-build-tooling

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/eks-anywhere-build-tooling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:02:33+00:00

## Project purpose

The EKS Anywhere Build Tooling repository contains the code to build artifacts corresponding to the various upstream dependency projects of Amazon EKS Anywhere. The build artifacts include container images, binary archives, and OVA image archives that will be consumed by the EKS Anywhere CLI during the cluster creation/deletion/upgrade workflow.

## Why this project is used

Build artifacts for upstream dependencies of Amazon EKS Anywhere - https://github.com/aws/eks-anywhere

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile, Python, HCL, Go Template, Roff
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/agext/levenshtein, github.com/aws/eks-distro-build-tooling/release, github.com/cloudflare/circl, github.com/containerd/typeurl/v2, github.com/cyphar/filepath-securejoin, github.com/docker/go-units, github.com/emirpasic/gods, github.com/fsnotify/fsnotify, github.com/ghodss/yaml, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/google/go-github/v53, github.com/google/go-querystring, github.com/google/gofuzz, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/jbenet/go-context, github.com/json-iterator/go, github.com/kevinburke/ssh_config, github.com/klauspost/cpuid/v2, github.com/magiconair/properties, github.com/mitchellh/mapstructure, github.com/moby/buildkit, github.com/moby/docker-image-spec, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pelletier/go-toml/v2, github.com/pjbgf/sha1cd, github.com/pkg/errors, github.com/planetscale/vtprotobuf, github.com/rodaine/table, github.com/sergi/go-diff, github.com/skeema/knownhosts, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, github.com/tonistiigi/go-csvvalue, github.com/xanzy/ssh-agent, go.uber.org/atomic, go.uber.org/multierr, go.uber.org/zap, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/ini.v1, gopkg.in/warnings.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/klog/v2, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: projects/aws/bottlerocket-bootstrap/pkg/providers/snow/main.go, projects/aws/bottlerocket-bootstrap/main.go, projects/aws/image-builder/main.go, projects/aws/upgrader/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: If you discover a potential security issue in this project, or think you may
- Security: have discovered a security issue, we ask that you notify AWS Security via our
- Security: [vulnerability reporting
- Security: page](http://aws.amazon.com/security/vulnerability-reporting/). Please do
- Security: **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/eks-anywhere-build-tooling/blob/main/README.md
- README SHA: 33a2f6e9d15903094c9678d016e50747a2732ae1
- Manifests: Makefile, tools/version-tracker/go.mod, tools/version-tracker/Makefile, projects/apache/cloudstack-cloudmonkey/Makefile, projects/aquasecurity/trivy/Makefile, projects/aws-containers/hello-eks-anywhere/Makefile
- Sampled source files: projects/aws/bottlerocket-bootstrap/pkg/providers/snow/main.go, projects/aws/bottlerocket-bootstrap/main.go, projects/aws/image-builder/main.go, projects/aws/upgrader/main.go
- Git tree state: captured
- Evidence fingerprint: bcd1d2fe3068d00ec7800635c3a917ca29c12e0a09644fd1e2e92245ebd6531b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
