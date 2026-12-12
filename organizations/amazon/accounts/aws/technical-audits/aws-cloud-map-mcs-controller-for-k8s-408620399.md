# aws/aws-cloud-map-mcs-controller-for-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-cloud-map-mcs-controller-for-k8s
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:45:39+00:00

## Project purpose

The AWS Cloud Map Multi-cluster Service Discovery Controller for Kubernetes (K8s) implements the Kubernetes KEP-1645: Multi-Cluster Services API and KEP-2149: ClusterId for ClusterSet identification, which allows services to communicate across multiple clusters. The implementation relies on AWS Cloud Map for enabling cross-cluster service discovery. We have detailed step-by-step setup guide!

## Why this project is used

K8s controller implementing Multi-Cluster Services API based on AWS Cloud Map.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/date, github.com/Azure/go-autorest/logger, github.com/Azure/go-autorest/tracing, github.com/PuerkitoBio/purell, github.com/PuerkitoBio/urlesc, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/servicediscovery, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful, github.com/evanphx/json-patch, github.com/form3tech-oss/jwt-go, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/golang/protobuf, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/uuid, github.com/imdario/mergo, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/testify, go.uber.org/atomic, go.uber.org/multierr, go.uber.org/zap, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, gomodules.xyz/jsonpatch/v2, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integration/janitor/runner/main.go, integration/shared/scenarios/runner/main.go, main.go, pkg/apis/about/v1alpha1/clusterproperty_types.go

## Setup and usage

- Installation: Perform the following installation steps on each participating cluster.
- Installation: - For multi-cluster service discovery and consumption, the controller should be installed on a minimum of 2 EKS clusters.
- Installation: - Participating clusters should be provisioned into a single AWS account, within a single AWS region.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-cloud-map-mcs-controller-for-k8s/blob/main/README.md
- README SHA: 7458d96033bd988a2e163b7004266315eff72722
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: integration/janitor/runner/main.go, integration/shared/scenarios/runner/main.go, main.go, pkg/apis/about/v1alpha1/clusterproperty_types.go
- Git tree state: captured
- Evidence fingerprint: 5b607ef6a8731b2654217595f028446d38e8e35a761368bdcfef11591d5eeca4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
