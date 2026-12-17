# aws/aws-application-networking-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-application-networking-k8s
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:43:41+00:00

## Project purpose

The Amazon VPC Lattice Gateway API Controller is an implementation of the Kubernetes Gateway API. This project is designed to run in a Kubernetes cluster and orchestrates AWS VPC Lattice resources using Kubernetes Custom Resource Definitions like Gateway and HTTPRoute.

## Why this project is used

A Kubernetes controller for Amazon VPC Lattice

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Babel, Jinja2, Markdown, MarkupSafe, PyYAML, Pygments, certifi, charset-normalizer, click, colorama, ghp-import, github.com/Masterminds/semver/v3, github.com/Pallinder/go-randomdata, github.com/aws/aws-application-networking-k8s, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/acm, github.com/aws/aws-sdk-go-v2/service/cloudwatchlogs, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/firehose, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/ram, github.com/aws/aws-sdk-go-v2/service/resourcegroupstaggingapi, github.com/aws/aws-sdk-go-v2/service/route53, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/aws-sdk-go-v2/service/vpclattice, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/gogo/protobuf, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/hashicorp/golang-lru/v2, github.com/imdario/mergo, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/miekg/dns, github.com/moby/spdystream, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/mxk/go-flowrate, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/samber/lo, github.com/sirupsen/logrus, github.com/spf13/pflag, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/mock, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/tomb.v1
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/aws-application-networking-k8s/main.go, pkg/apis/applicationnetworking/v1alpha1/accesslogpolicy_types.go, pkg/apis/applicationnetworking/v1alpha1/authpolicy_types.go, pkg/apis/applicationnetworking/v1alpha1/common.go

## Setup and usage

- Getting started: Once you have a good understanding of the API at a higher-level, check out
- Getting started: [getting started][getting-started] to install your first Gateway controller and try out

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-application-networking-k8s/blob/main/README.md
- README SHA: 5a6ca9185746d76f7f1416f52d0e34dd17757bb0
- Manifests: Dockerfile, go.mod, Makefile, requirements.txt, test/go.mod
- Sampled source files: cmd/aws-application-networking-k8s/main.go, pkg/apis/applicationnetworking/v1alpha1/accesslogpolicy_types.go, pkg/apis/applicationnetworking/v1alpha1/authpolicy_types.go, pkg/apis/applicationnetworking/v1alpha1/common.go
- Git tree state: captured
- Evidence fingerprint: b6cd975a5b32014e2f8683e7740f3de09ce0405056dd530ea98260877b84786f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
