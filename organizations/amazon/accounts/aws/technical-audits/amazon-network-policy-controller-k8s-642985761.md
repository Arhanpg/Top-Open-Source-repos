# aws/amazon-network-policy-controller-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-network-policy-controller-k8s
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:15:35+00:00

## Project purpose

Controller for Kubernetes NetworkPolicy resources.

## Why this project is used

Controller for Kubernetes NetworkPolicy resources.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Python, Mustache, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/golang/mock, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/json-iterator/go, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/samber/lo, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, cmd/main_test.go, pkg/config/configmap_manager.go, pkg/config/controller_config.go

## Setup and usage

- Getting Started: When you create a new Amazon EKS cluster, the network policy controller is automatically installed on the EKS control plane. It actively monitors the creation of network policies within your cluster and reconciles policy endpoints. Subsequently, the controller instructs the node agent to create or update eBPF programs on the node by publishing pod 
- Getting Started: Stay tuned for additional instructions for installing Network Policy Controller on nodes. The controller image is published to AWS ECR.
- Getting Started: The controller does not require any IAM policies. It does not make AWS API calls.

## Limitations and caveats

- Security Disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the
- Security Disclosures: instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/amazon-network-policy-controller-k8s/blob/main/README.md
- README SHA: ca92d7dcf9847c68200280902725cbd11f9e9ff9
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, cmd/main_test.go, pkg/config/configmap_manager.go, pkg/config/controller_config.go
- Git tree state: captured
- Evidence fingerprint: 66333d32ca0f1b58f8905e16e29e10c326b4b5642dfbc95110c25f10e751e802

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
