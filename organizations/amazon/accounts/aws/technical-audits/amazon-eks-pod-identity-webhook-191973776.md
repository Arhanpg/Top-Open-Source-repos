# aws/amazon-eks-pod-identity-webhook

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-eks-pod-identity-webhook
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:03:50+00:00

## Project purpose

This webhook is for mutating pods that will require AWS IAM access.

## Why this project is used

Amazon EKS Pod Identity Webhook

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/uuid, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: hack/self-hosted/main.go, main.go, pkg/annotations.go, pkg/cache/cache.go

## Setup and usage

- Usage with Windows container workloads: To ensure workloads are scheduled on windows nodes have the right environment variables, they must have a nodeSelector targeting windows it must run on. Workloads targeting windows nodes using nodeAffinity are currently not supported.
- Usage with Windows container workloads: beta.kubernetes.io/os: windows
- Usage with Windows container workloads: Or for Kubernetes 1.14+
- Usage with Windows container workloads: kubernetes.io/os: windows
- Usage with Windows container workloads: [1]: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html
- Usage with Windows container workloads: [2]: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- Usage with non-root container user: When running a container with a non-root user, you need to give the container access to the token file by setting the fsGroup field in the securityContext object.
- Usage: Usage of amazon-eks-pod-identity-webhook:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-eks-pod-identity-webhook/blob/master/README.md
- README SHA: bc3306dc2b221e31c8b635f591723f418ab6f560
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: hack/self-hosted/main.go, main.go, pkg/annotations.go, pkg/cache/cache.go
- Git tree state: captured
- Evidence fingerprint: d2894f181fd28d847d3893d6a9195dc38d0f29eedda31fd2e33344f933f706b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
