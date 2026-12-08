# awslabs/amazon-eks-ami

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-eks-ami
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:02:24+00:00

## Project purpose

> [!IMPORTANT] > Amazon EKS stopped publishing EKS-optimized Amazon Linux 2 (AL2) AMIs on November 26, 2025. AL2023 and Bottlerocket based AMIs for Amazon EKS are available for all supported Kubernetes versions including 1.33 and higher.

## Why this project is used

Packer configuration for building a custom EKS AMI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, HCL, PowerShell, Makefile, Python, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, cel.dev/cel-go, cel.dev/expr, dario.cat/mergo, github.com/antlr4-go/antlr/v4, github.com/avast/retry-go/v5, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/godbus/dbus/v5, github.com/inconshreveable/mousetrap, github.com/integrii/flaggy, github.com/json-iterator/go, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pelletier/go-toml/v2, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.opentelemetry.io/otel, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/inf.v0, k8s.io/api, k8s.io/apimachinery, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubelet, k8s.io/utils, mitmproxy, moto, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nodeadm/cmd/nodeadm-internal/main.go, nodeadm/cmd/nodeadm-wasm/main.go, nodeadm/cmd/nodeadm/main.go, .github/actions/bot/index.js

## Setup and usage

- 🚀 Getting started: If you are new to Amazon EKS, we recommend that you follow
- 🚀 Getting started: chapter in the Amazon EKS User Guide. If you already have a cluster, and you
- 🚀 Getting started: want to launch a node group with your new AMI, see [Launching Amazon EKS Worker
- 🚀 Getting started: Nodes](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html).

## Limitations and caveats

- 🔒 Security: For security issues or concerns, please do not open an issue or pull request on GitHub. Please report any suspected or confirmed security issues to AWS Security.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-eks-ami/blob/main/README.md
- README SHA: e21e2557e491a6b66ddf0aebce35b51bfd0b063f
- Manifests: Makefile, nodeadm/go.mod, nodeadm/Makefile, .github/actions/bot/package.json, nodeadm/test/e2e/infra/Dockerfile, nodeadm/test/e2e/infra/requirements.txt
- Sampled source files: nodeadm/cmd/nodeadm-internal/main.go, nodeadm/cmd/nodeadm-wasm/main.go, nodeadm/cmd/nodeadm/main.go, .github/actions/bot/index.js
- Git tree state: captured
- Evidence fingerprint: 3c5ef016933d2e0ded014e748272626596e2f4d724fe9d8fe0bc5115d572badf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
