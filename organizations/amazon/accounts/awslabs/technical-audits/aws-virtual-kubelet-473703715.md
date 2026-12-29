# awslabs/aws-virtual-kubelet

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-virtual-kubelet
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:13:57+00:00

## Project purpose

**This repository has been archived, and no additional maintenance, development, bug fixes, or security fixes should be expected. No issues or pull requests will be addressed on this repository going forward. This repository remains visible for historical reference, but we do not support or recommend usage of the contents of this repository. If you fork this repository, please be mindful to respect the licensing and copyright attribution of its contents, as archiving the repository does not change the ownership or permissions of the contents.**

## Why this project is used

**This repository has been archived, and no additional maintenance, development, bug fixes, or security fixes should be expected. No issues or pull requests will be addressed on this repository going forward. This repository remains visible for historical reference, but we do not support or recommend usage of the contents of this repository. If you fork this repository, please be mindful to respect the licensing and copyright attribution of its contents, as archiving the repository does not change the ownership or permissions of the contents.**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/PuerkitoBio/purell, github.com/PuerkitoBio/urlesc, github.com/aws/aws-cdk-go/awscdk/v2, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/constructs-go/constructs/v10, github.com/aws/jsii-runtime-go, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blang/semver, github.com/cespare/xxhash/v2, github.com/creasty/defaults, github.com/davecgh/go-spew, github.com/docker/spdystream, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/spec, github.com/go-openapi/swag, github.com/gogo/googleapis, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/googleapis/gnostic, github.com/gorilla/mux, github.com/hashicorp/golang-lru, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions, github.com/mitchellh/go-homedir, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/virtual-kubelet/node-cli, github.com/virtual-kubelet/virtual-kubelet, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/apiserver, k8s.io/client-go, k8s.io/component-base, k8s.io/klog, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/apiserver-network-proxy/konnectivity-client, sigs.k8s.io/controller-runtime, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/virtual-kubelet/main.go, deploy/vkstack/vkstack.go, deploy/vkstack/vkstack_test.go, internal/awsutils/ec2_client.go

## Setup and usage

- Usage: 1. Create an ECR repository in your AWS account.
- Usage: aws ecr create-repository --repository-name aws-virtual-kubelet
- Usage: 2. in the Makefile, change the REGISTRY_ID to your AWS Account ID, the REGION to your desired AWS Region, and the IMAGE_NAME to the name of the created ECR repository.
- Usage: 3. Build the virtual kubelet docker image, and push it to ECR.
- Usage: 4. Create an S3 Bucket
- Usage: aws s3 mb s3://vk-bootstrap-agent
- Usage: 5. Build the Bootstrap Agent and upload to s3
- Usage: cd examples/bootstrap_agent

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-virtual-kubelet/blob/main/README.md
- README SHA: 909bab7568f3015fa3553026a1e532596fe4e688
- Manifests: go.mod, Makefile, build/ci/Dockerfile, deploy/vkstack/go.mod, vendor/go.opencensus.io/Makefile, vendor/google.golang.org/grpc/Makefile
- Sampled source files: cmd/virtual-kubelet/main.go, deploy/vkstack/vkstack.go, deploy/vkstack/vkstack_test.go, internal/awsutils/ec2_client.go
- Git tree state: captured
- Evidence fingerprint: 2455d03a572be959466bd866303482ef2fd9213ccc0f5b72ba4a570ae6be33fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
