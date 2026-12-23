# aws/aws-k8s-tester

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-k8s-tester
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:15:27+00:00

## Project purpose

This project will use rolling releases going forward; we recommend fetching the latest commit: go install github.com/aws/aws-k8s-tester/...@HEAD

## Why this project is used

Tools for testing Kubernetes on AWS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Dockerfile, Shell, Go Template, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/monitoring, cloud.google.com/go/storage, cuelabs.dev/go/oci/ociregistry, cuelang.org/go, dario.cat/mergo, github.com/AliyunContainerService/ack-ram-tool/pkg/credentials/provider, github.com/Azure/azure-sdk-for-go, github.com/Azure/go-ansiterm, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/azure/auth, github.com/Azure/go-autorest/autorest/azure/cli, github.com/Azure/go-autorest/autorest/date, github.com/Azure/go-autorest/logger, github.com/Azure/go-autorest/tracing, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/MakeNowJust/heredoc/v2, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/ThalesIgnite/crypto11, github.com/agnivade/levenshtein, github.com/alibabacloud-go/alibabacloud-gateway-spi, github.com/alibabacloud-go/cr-20160607, github.com/alibabacloud-go/cr-20181201, github.com/alibabacloud-go/darabonba-openapi, github.com/alibabacloud-go/debug, github.com/alibabacloud-go/endpoint-util, github.com/alibabacloud-go/openapi-util, github.com/alibabacloud-go/tea, github.com/alibabacloud-go/tea-utils, github.com/alibabacloud-go/tea-utils/v2, github.com/alibabacloud-go/tea-xml, github.com/aliyun/credentials-go, github.com/asaskevich/govalidator, github.com/avast/retry-go/v4, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/autoscaling, github.com/aws/aws-sdk-go-v2/service/cloudformation, github.com/aws/aws-sdk-go-v2/service/cloudtrail, github.com/aws/aws-sdk-go-v2/service/cloudwatch, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/ecrpublic, github.com/aws/aws-sdk-go-v2/service/efs, github.com/aws/aws-sdk-go-v2/service/eks, github.com/aws/aws-sdk-go-v2/service/elasticloadbalancing, github.com/aws/aws-sdk-go-v2/service/elasticloadbalancingv2, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/outposts, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/s3files, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/ssm, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/awslabs/amazon-ecr-credential-helper/ecr-login, github.com/awslabs/operatorpkg, github.com/beorn7/perks, github.com/blang/semver, github.com/blang/semver/v4, github.com/buildkite/agent/v3, github.com/buildkite/go-pipeline, github.com/buildkite/interpolate, github.com/buildkite/roko, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/chrismellard/docker-credential-acr-env, github.com/clbanning/mxj/v2, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/cloudflare/circl, github.com/cncf/xds/go, github.com/cockroachdb/apd/v3, github.com/common-nighthawk/go-figure, github.com/containerd/stargz-snapshotter/estargz
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/kubetest2-eksapi-janitor/main.go, cmd/kubetest2-eksapi/main.go, cmd/kubetest2-eksctl/main.go, cmd/kubetest2-tester-ginkgo-v1/main.go

## Setup and usage

- Installation: This project will use rolling releases going forward; we recommend fetching the latest commit:
- Installation: go install github.com/aws/aws-k8s-tester/...@HEAD
- Installation: You'll need the standard kubetest tools as well:
- Installation: go install sigs.k8s.io/kubetest2/...@latest
- Usage: **Auto-detect cluster version**
- Usage: The deployers will search for a file called kubernetes-version.txt on your PATH.
- Usage: This file should contain a valid tag for a Kubernetes release.
- Usage: The --kubernetes-version flag can be omitted if this file exists.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-k8s-tester/blob/main/README.md
- README SHA: b8f0babf130df6ffc2e619319c61ca9ce49c5b76
- Manifests: Dockerfile, go.mod, Makefile, test/images/efa/Dockerfile, test/images/neuron-inference/Dockerfile, test/images/neuron-training/Dockerfile
- Sampled source files: cmd/kubetest2-eksapi-janitor/main.go, cmd/kubetest2-eksapi/main.go, cmd/kubetest2-eksctl/main.go, cmd/kubetest2-tester-ginkgo-v1/main.go
- Git tree state: captured
- Evidence fingerprint: 1936bd694c2382bf3f4ba722c8b10d065ceb1fb70a3b72f01c30bbb0ff9e0fbf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
