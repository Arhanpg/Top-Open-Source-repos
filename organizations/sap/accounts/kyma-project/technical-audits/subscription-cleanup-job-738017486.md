# kyma-project/subscription-cleanup-job

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/subscription-cleanup-job
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:45:33+00:00

## Project purpose

Subscription Cleanup Job (SCJ) is a subcomponent of Kyma Control Plane for the cleanup of managed subscriptions from Hyperscaler Account Pool (HAP).

## Why this project is used

subscription-cleanup-job

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/resources/armresources, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/core/json, github.com/go-openapi/go-yaml, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/golang-jwt/jwt/v5, github.com/google/gnostic-models, github.com/google/uuid, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/kyma-project/kyma-environment-broker, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/browser, github.com/sirupsen/logrus, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/vrischmann/envconfig, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/subscriptioncleanup/main.go, cmd/subscriptioncleanup/cloudprovider/alicloud.go, cmd/subscriptioncleanup/cloudprovider/aws.go, cmd/subscriptioncleanup/cloudprovider/azure.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/subscription-cleanup-job/blob/main/README.md
- README SHA: 9a2a30ef89f1493c31653054f47a161a92fe227b
- Manifests: go.mod, Makefile
- Sampled source files: cmd/subscriptioncleanup/main.go, cmd/subscriptioncleanup/cloudprovider/alicloud.go, cmd/subscriptioncleanup/cloudprovider/aws.go, cmd/subscriptioncleanup/cloudprovider/azure.go
- Git tree state: captured
- Evidence fingerprint: e779e65e5d1c5d496b3eb3f78885116f06cd62124948dfc1d915bc8f4c721e14

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
