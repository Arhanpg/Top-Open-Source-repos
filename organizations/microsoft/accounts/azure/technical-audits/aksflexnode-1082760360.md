# Azure/AKSFlexNode

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AKSFlexNode
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:15:27+00:00

## Project purpose

AKS Flex Node extends Azure Kubernetes Service (AKS) to virtual machines and bare metal hosts that you manage. Use Flex nodes when selected workloads need compute outside standard AKS node pools, such as capacity in another region, on-premises hardware, or specialized accelerators.

## Why this project is used

Connecting a node to AKS cluster from anywhere

## Core features

- Attach customer-managed virtual machines or bare metal hosts to an AKS cluster.: Attach customer-managed virtual machines or bare metal hosts to an AKS cluster.
  - Evidence: README.md#Key features and scenarios
- Use amd64 or arm64 Linux hosts running Ubuntu 24.04.: Use amd64 or arm64 Linux hosts running Ubuntu 24.04.
  - Evidence: README.md#Key features and scenarios
- Authenticate the host to Azure with Azure Arc managed identity, Azure VM managed identity, or a service principal.: Authenticate the host to Azure with Azure Arc managed identity, Azure VM managed identity, or a service principal.
  - Evidence: README.md#Key features and scenarios
- Run the Kubernetes worker components in an isolated nspawn environment.: Run the Kubernetes worker components in an isolated nspawn environment.
  - Evidence: README.md#Key features and scenarios
- Apply node settings and lifecycle operations through an AKS Flex node pool and Machine resources.: Apply node settings and lifecycle operations through an AKS Flex node pool and Machine resources.
  - Evidence: README.md#Key features and scenarios
- Use customer-managed networking to connect AKS-managed nodes, Flex nodes, pods, and Kubernetes services.: Use customer-managed networking to connect AKS-managed nodes, Flex nodes, pods, and Kubernetes services.
  - Evidence: README.md#Key features and scenarios
- Evaluate specialized hardware scenarios, including NVIDIA and AMD GPU hosts.: Evaluate specialized hardware scenarios, including NVIDIA and AMD GPU hosts.
  - Evidence: README.md#Key features and scenarios

## Technology stack

- Languages: Go, Shell, Python, Bicep, Makefile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/AdaLogics/go-fuzz-headers, github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/azidentity/cache, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/containerservice/armcontainerservice/v8, github.com/Azure/azure-sdk-for-go/sdk/resourcemanager/containerservice/armcontainerservice/v9, github.com/Azure/go-autorest, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/date, github.com/Azure/go-autorest/logger, github.com/Azure/go-autorest/tracing, github.com/Azure/kubelogin, github.com/Azure/unbounded, github.com/AzureAD/microsoft-authentication-extensions-for-go/cache, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/Masterminds/semver/v3, github.com/apex/log, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/containerd/log, github.com/containerd/platforms, github.com/cpuguy83/go-md2man/v2, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/docker/go-units, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/golang-jwt/jwt/v4, github.com/golang-jwt/jwt/v5, github.com/google/gnostic-models, github.com/google/pprof, github.com/google/renameio/v2, github.com/google/uuid, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/keybase/go-keychain, github.com/klauspost/compress, github.com/klauspost/pgzip, github.com/kylelemons/godebug, github.com/moby/sys/user, github.com/moby/sys/userns, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/opencontainers/runtime-spec, github.com/opencontainers/umoci, github.com/pandatix/go-abnf, github.com/pkg/browser, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rootless-containers/proto/go-proto, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/tidwall/gjson, github.com/tidwall/match, github.com/tidwall/pretty, github.com/urfave/cli, github.com/vbatts/go-mtree, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/aks-flex-controller/main.go, cmd/aks-flex-node/main.go, cmd/aks-flex-node/cli_docs_test.go, cmd/aks-flex-node/main_test.go

## Setup and usage

- Getting started: The primary deployment workflow uses:
- Getting started: - a public AKS cluster for the repository's end-to-end walkthrough;
- Getting started: - an AKS cluster created without a built-in network plugin;
- Getting started: - Unbounded-Net on the AKS-managed nodes and Flex nodes;
- Getting started: - private Layer 3 connectivity between the AKS-managed node network and the Flex node host network;
- Getting started: - a prepared Ubuntu 24.04 host with an Azure Arc managed identity, Azure VM managed identity, or service principal.
- Getting started: Plan AKS API access and node connectivity separately. A public API endpoint allows the host to contact the Kubernetes API server, but it doesn't provide connectivity between AKS-managed nodes, Flex nodes, pods, or kubelet callback endpoints.
- Usage guides and topics: - Documentation - Choose deployment, architecture, reference, lab, or contributor guidance.

## Limitations and caveats

- Development and security: - Development guide - Build, test, and contribute to the project.
- Development and security: - Security policy - Report security vulnerabilities privately.

## Evidence and provenance

- README: https://github.com/Azure/AKSFlexNode/blob/main/README.md
- README SHA: 5f49667ecaa284056a577a5c2d67fc2689d7d4cd
- Manifests: go.mod, Makefile
- Sampled source files: cmd/aks-flex-controller/main.go, cmd/aks-flex-node/main.go, cmd/aks-flex-node/cli_docs_test.go, cmd/aks-flex-node/main_test.go
- Git tree state: captured
- Evidence fingerprint: c4c8a73265b711c3b7dd9d7d36e89172bf2e95c94630167301535d588fdea876

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
