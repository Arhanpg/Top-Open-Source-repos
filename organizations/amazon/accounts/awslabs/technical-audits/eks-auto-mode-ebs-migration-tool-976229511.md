# awslabs/eks-auto-mode-ebs-migration-tool

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/eks-auto-mode-ebs-migration-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:31:28+00:00

## Project purpose

The eks-auto-mode-ebs-migration-tool is used to migrate a Persistent Volume Claim from a standard EBS CSI StorageClass (ebs.csi.aws.com) to the EKS Auto EBS CSI StorageClass (ebs.csi.eks.amazonaws.com) or vice-versa.

## Why this project is used

The eks-auto-mode-ebs-migration-tool is used to migrate a Persistent Volume Claim from a standard EBS CSI StorageClass (ebs.csi.aws.com) to the EKS Auto EBS CSI StorageClass (ebs.csi.eks.amazonaws.com) or vice-versa.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Go Template, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/eks, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/google/gnostic-models, github.com/google/uuid, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/samber/lo, github.com/spf13/pflag, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/csi-translation-lib, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/eks-auto-mode-ebs-migration-tool/main.go, pkg/k8s/util.go, pkg/k8s/util_test.go, pkg/migrator/config.go

## Setup and usage

- Installation: Binaries are available on the releases page, or you can install via Homebrew
- Installation: brew install eks-auto-mode-ebs-migration-tool
- Sample Usage: First, run the tool in dry-run mode (the default) to perform all validation checks:
- Sample Usage: % export AWS_REGION=us-west-2
- Sample Usage: % export AWS_PROFILE=myprofile
- Sample Usage: % ./eks-auto-mode-ebs-migration-tool --cluster-name my-cluster-name --pvc-name my-pvc-name -storageclass new-storage-class
- Sample Usage: 2025/03/31 10:06:36 running in dry-run mode
- Sample Usage: 2025/03/31 10:06:38 Found PVC default/my-pvc-name

## Limitations and caveats

- Security Information: When you build solutions on Amazon Web Services, security responsibilities are shared between you and Amazon Cloud. This Shared Responsibility Model reduces your operational burden due to the Amazon Web Services operations, management, and control components, including host operations The physical security of the system, the virtualization layer, a

## Evidence and provenance

- README: https://github.com/awslabs/eks-auto-mode-ebs-migration-tool/blob/main/README.md
- README SHA: 66b6345d9b6a2f844c0ebf4e04e41c0b14f14e6d
- Manifests: go.mod, Makefile, example-migration/Makefile
- Sampled source files: cmd/eks-auto-mode-ebs-migration-tool/main.go, pkg/k8s/util.go, pkg/k8s/util_test.go, pkg/migrator/config.go
- Git tree state: captured
- Evidence fingerprint: 6e2e7a8d10e784fcc57becfc06ff0d646bcb6ecb03e2bea93a569fae91cab346

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
