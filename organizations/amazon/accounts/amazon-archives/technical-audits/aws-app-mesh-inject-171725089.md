# amazon-archives/aws-app-mesh-inject

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-app-mesh-inject
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T15:05:48+00:00

## Project purpose

The AWS App Mesh Kubernetes sidecar injecting Admission Controller.

## Why this project is used

AWS AppMesh sidecar injector for EKS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/davecgh/go-spew, github.com/evanphx/json-patch, github.com/gogo/protobuf, github.com/golang/protobuf, github.com/google/gofuzz, github.com/googleapis/gnostic, github.com/imdario/mergo, github.com/json-iterator/go, github.com/konsorten/go-windows-terminal-sequences, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/spf13/pflag, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/appengine, gopkg.in/inf.v0, gopkg.in/yaml.v2, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog, k8s.io/kube-openapi, k8s.io/kubernetes, k8s.io/utils, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/app-mesh-inject/main.go, pkg/config/config.go, pkg/config/constants.go, pkg/config/validation.go

## Setup and usage

- Installation: Please reference the install instructions.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-app-mesh-inject/blob/master/README.md
- README SHA: 74cae233dcc9ac28025cd780d9949aace58a7863
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/app-mesh-inject/main.go, pkg/config/config.go, pkg/config/constants.go, pkg/config/validation.go
- Git tree state: captured
- Evidence fingerprint: c36a7c537aefc4190119d2b4f7569850851a39bcbfab3b2578e750b7ee312a76

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
