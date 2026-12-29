# aws-samples/amazon-eks-ami-rhel

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-ami-rhel
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:33:34+00:00

## Project purpose

> [!IMPORTANT] > - A new parameter was added to the Makefile to show the RHEL version in the AMI name. Rather than making this dynamic and accounting for all different AMI source naming conventions, this is user defined through a *rhel_version* parameter, defaulting to 8.10. > - To remain in sync with the upstream EKS AMI GitHub repo, the executable files and scripts that were previously in the shared provisioners directory, have been moved to the rhel directory.

## Why this project is used

This is a Red Hat Enterprise Linux specific forked version of the official awslabs amazon-eks-ami repository.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Python, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, dario.cat/mergo, github.com/antlr4-go/antlr/v4, github.com/avast/retry-go/v5, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/coreos/go-systemd/v22, github.com/davecgh/go-spew, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/godbus/dbus/v5, github.com/google/cel-go, github.com/google/go-cmp, github.com/inconshreveable/mousetrap, github.com/integrii/flaggy, github.com/json-iterator/go, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/pelletier/go-toml/v2, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.opentelemetry.io/otel, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/kubelet, k8s.io/utils, mitmproxy, moto, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nodeadm/cmd/nodeadm-internal/main.go, nodeadm/cmd/nodeadm-wasm/main.go, nodeadm/cmd/nodeadm/main.go, nodeadm/internal/cli/main.go

## Setup and usage

- 🚀 Getting started: If you are new to Amazon EKS, we recommend that you follow
- 🚀 Getting started: chapter in the Amazon EKS User Guide. If you already have a cluster, and you
- 🚀 Getting started: want to launch a node group with your new AMI, see [Launching Amazon EKS Worker
- 🚀 Getting started: Nodes](https://docs.aws.amazon.com/eks/latest/userguide/launch-workers.html).

## Limitations and caveats

- 🔒 Security: For security issues or concerns, please do not open an issue or pull request on GitHub. Please report any suspected or confirmed security issues to AWS Security https://aws.amazon.com/security/vulnerability-reporting/

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-ami-rhel/blob/main/README.md
- README SHA: 813a8e36f78d8aaba3ee34eb4eaa983efc49bb3c
- Manifests: Makefile, nodeadm/go.mod, nodeadm/Makefile, nodeadm/test/e2e/infra/Dockerfile, nodeadm/test/e2e/infra/requirements.txt, nodeadm/vendor/go.uber.org/multierr/Makefile
- Sampled source files: nodeadm/cmd/nodeadm-internal/main.go, nodeadm/cmd/nodeadm-wasm/main.go, nodeadm/cmd/nodeadm/main.go, nodeadm/internal/cli/main.go
- Git tree state: captured
- Evidence fingerprint: 32f0d3cd6120939b13b996d4a233a378f9d233242db20fd19100af001de7ce38

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
