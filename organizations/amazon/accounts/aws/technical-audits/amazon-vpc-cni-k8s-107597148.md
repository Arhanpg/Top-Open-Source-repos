# aws/amazon-vpc-cni-k8s

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-vpc-cni-k8s
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:48:56+00:00

## Project purpose

Networking plugin for pod networking in Kubernetes using Elastic Network Interfaces on AWS.

## Why this project is used

Networking plugin repository for pod networking in Kubernetes using Elastic Network Interfaces on AWS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Mustache, Go Template, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Azure/go-ansiterm, github.com/BurntSushi/toml, github.com/MakeNowJust/heredoc, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Masterminds/squirrel, github.com/ProtonMail/go-crypto, github.com/apparentlymart/go-cidr, github.com/asaskevich/govalidator, github.com/aws/amazon-vpc-cni-k8s, github.com/aws/amazon-vpc-cni-k8s/test/agent, github.com/aws/amazon-vpc-resource-controller-k8s, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/autoscaling, github.com/aws/aws-sdk-go-v2/service/cloudformation, github.com/aws/aws-sdk-go-v2/service/cloudwatch, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/eks, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/sagemaker, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/chai2010/gettext-go, github.com/cloudflare/circl, github.com/containernetworking/cni, github.com/containernetworking/plugins, github.com/coreos/go-iptables, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/dylibso/observe-sdk/go, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/exponent-io/jsonpath, github.com/extism/go-sdk, github.com/fatih/color, github.com/fluxcd/cli-utils, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-errors/errors, github.com/go-gorp/gorp/v3, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/gobwas/glob, github.com/gofrs/flock, github.com/golang/mock, github.com/google/btree, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/nftables, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/gosuri/uitable, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/huandu/xstrings, github.com/ianlancetaylor/demangle, github.com/inconshreveable/mousetrap, github.com/jmoiron/sqlx, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/lann/builder, github.com/lann/ps, github.com/lib/pq, github.com/liggitt/tabwriter, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mdlayher/netlink, github.com/vishvananda/netlink, github.com/vishvananda/netns, go.uber.org/multierr, go.uber.org/zap, golang.org/x/sys, gopkg.in/natefinch/lumberjack.v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/aws-k8s-agent/main.go, cmd/aws-vpc-cni-init/main.go, cmd/aws-vpc-cni/main.go, cmd/cni-metrics-helper/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): Valid Values: strict, standard
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): Once ENABLE_POD_ENI is set to true, this value controls how the traffic of pods with the security group behaves.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * strict mode: all inbound/outbound traffic from pod with security group will be enforced by security group rules. This is the **default** mode if POD_SECURITY_GROUP_ENFORCING_MODE is not set.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * strict mode is supported when kube-proxy configured in iptables mode (default with EKS). If kube-proxy is configured in ipvs mode, please set POD_SECURITY_GROUP_ENFORCING_MODE to standard.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * standard mode: the traffic of pod with security group behaves same as pods without a security group, except that each pod occupies a dedicated branch ENI.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * inbound traffic to pod with security group from another host will be enforced by security group rules.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * outbound traffic from pod with security group to another host in the same VPC will be enforced by security group rules.
- POD_SECURITY_GROUP_ENFORCING_MODE (v1.11.0+): * inbound/outbound traffic from another pod on the same host or another service on the same host(such as kubelet/nodeLocalDNS) won't be enforced by security group rules.

## Evidence and provenance

- README: https://github.com/aws/amazon-vpc-cni-k8s/blob/master/README.md
- README SHA: 64fdfca47216d1e5d02d2632c0b82c3fe9097b11
- Manifests: go.mod, Makefile, test/agent/Dockerfile, test/agent/go.mod, test/agent/Makefile, test/_cmd/packet-verifier/Dockerfile
- Sampled source files: cmd/aws-k8s-agent/main.go, cmd/aws-vpc-cni-init/main.go, cmd/aws-vpc-cni/main.go, cmd/cni-metrics-helper/main.go
- Git tree state: captured
- Evidence fingerprint: 8ba81edcc798cdd75cf0d152c8da2f60b305481257cedf4f2e3e2a53363c2b93

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
