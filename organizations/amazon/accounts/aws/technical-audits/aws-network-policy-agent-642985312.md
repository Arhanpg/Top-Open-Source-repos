# aws/aws-network-policy-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-network-policy-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:28:05+00:00

## Project purpose

Amazon EKS Network Policy Agent is a daemonset that is responsible for enforcing configured network policies on the cluster. Network policy support is a feature of the Amazon VPC CNI.

## Why this project is used

Network Policy Agent is a daemonset that is responsible for enforcing configured network policies on the cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, C, Shell, Python, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/aws/amazon-network-policy-controller-k8s, github.com/aws/amazon-vpc-cni-k8s, github.com/aws/aws-ebpf-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/cilium/ebpf, github.com/containernetworking/plugins, github.com/coreos/go-iptables, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/golang/mock, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/moby/spdystream, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/samber/lo, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/vishvananda/netlink, github.com/vishvananda/netns, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/natefinch/lumberjack.v2, k8s.io/api
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cli/main.go, cmd/cliv6/main.go, main.go, cmd/cli/cli-selector/cli-all.go

## Setup and usage

- Getting Started: You’ll need a Kubernetes cluster version 1.25+ to run against. You can use KIND to get a local cluster for testing, or run against a remote cluster.
- Getting Started: **Note:** Your controller will automatically use the current context in your kubeconfig file (i.e. whatever cluster kubectl cluster-info shows).

## Limitations and caveats

- Security Disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the
- Security Disclosures: instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/aws-network-policy-agent/blob/main/README.md
- README SHA: 8d193f2494f6497df6bb3c1aeee7c2c2372f215c
- Manifests: Dockerfile, go.mod, Makefile, test/agent/Dockerfile, test/agent/go.mod
- Sampled source files: cmd/cli/main.go, cmd/cliv6/main.go, main.go, cmd/cli/cli-selector/cli-all.go
- Git tree state: captured
- Evidence fingerprint: 243b11390745b78d676248d742a738713a2c3f2dd760a9dac3b66c4450819caf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
