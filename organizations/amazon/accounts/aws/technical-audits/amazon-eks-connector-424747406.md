# aws/amazon-eks-connector

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-eks-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:55:29+00:00

## Project purpose

EKS Connector is a client-side agent that connects any Kubernetes cluster to AWS.

## Why this project is used

EKS Connector is a client-side agent that connects any Kubernetes cluster to AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/davecgh/go-spew, github.com/evanphx/json-patch, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/googleapis/gnostic, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/magiconair/properties, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pelletier/go-toml, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/jwalterweatherman, github.com/spf13/pflag, github.com/spf13/viper, github.com/stretchr/objx, github.com/stretchr/testify, github.com/subosito/gotenv, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/ini.v1, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/init.go, cmd/root.go, cmd/server.go, pkg/agent/auth.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-eks-connector/blob/main/README.md
- README SHA: 78a5aa16a025a2cc69496354e26f551e4f36c0d6
- Manifests: go.mod, Makefile, configuration/Dockerfile, vendor/gopkg.in/ini.v1/Makefile, vendor/github.com/hashicorp/hcl/Makefile, vendor/github.com/jmespath/go-jmespath/Makefile
- Sampled source files: cmd/init.go, cmd/root.go, cmd/server.go, pkg/agent/auth.go
- Git tree state: captured
- Evidence fingerprint: 7d46765f6aad860ef747121372280c1a5edf9707745a653697958ee5eeabb52f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
