# NVIDIA/doca-platform

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/doca-platform
- Default branch: public-main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:21:34+00:00

## Project purpose

DOCA Platform Framework (DPF) is a system that provisions and orchestrates NVIDIA BlueField DPUs in cloud environments.

## Why this project is used

DOCA Platform manages provisioning and service orchestration for Bluefield DPUs

## Core features

- **Kubernetes Integration**: Streamlines DPU provisioning and management via Kubernetes APIs.: **Kubernetes Integration**: Streamlines DPU provisioning and management via Kubernetes APIs.
  - Evidence: README.md#Key Features
- **DPU Service Orchestration**: Enables efficient deployment and orchestration of services on DPUs.: **DPU Service Orchestration**: Enables efficient deployment and orchestration of services on DPUs.
  - Evidence: README.md#Key Features
- **Cluster Management**: Simplifies the management of DPUs within Kubernetes clusters.: **Cluster Management**: Simplifies the management of DPUs within Kubernetes clusters.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Go, Shell, Makefile, Go Template, HTML, Dockerfile, Mustache
- Frameworks/libraries: Unknown / not established
- Dependency names: antrea.io/antrea, antrea.io/libOpenflow, antrea.io/ofnet, cel.dev/expr, dario.cat/mergo, github.com/BurntSushi/toml, github.com/Masterminds/goutils, github.com/Masterminds/semver/v3, github.com/Masterminds/sprig/v3, github.com/Mellanox/maintenance-operator/api, github.com/Mellanox/nic-configuration-operator, github.com/Mellanox/rdmamap, github.com/Microsoft/go-winio, github.com/ProtonMail/go-crypto, github.com/anchore/go-lzo, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v4, github.com/cenkalti/backoff/v5, github.com/cenkalti/hub, github.com/cenkalti/rpc2, github.com/cespare/xxhash/v2, github.com/cloudflare/circl, github.com/container-storage-interface/spec, github.com/containernetworking/cni, github.com/containernetworking/plugins, github.com/contiv/libovsdb, github.com/coreos/go-iptables, github.com/cyphar/filepath-securejoin, github.com/davecgh/go-spew, github.com/diskfs/go-diskfs, github.com/djherbis/times, github.com/elliotwutingfeng/asciiset, github.com/emicklei/go-restful/v3, github.com/emirpasic/gods, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fluxcd/pkg/apis/meta, github.com/fluxcd/pkg/runtime, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-git/gcfg, github.com/go-git/go-billy/v5, github.com/go-git/go-git/v5, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-ole/go-ole, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-resty/resty/v2, github.com/go-task/slim-sprig/v3, github.com/gobuffalo/flect, github.com/godbus/dbus/v5, github.com/gogo/protobuf, github.com/golang/glog, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/gorilla/websocket, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-cleanhttp, github.com/hashicorp/go-hclog, github.com/hashicorp/go-multierror, github.com/hashicorp/go-plugin, github.com/hashicorp/go-retryablehttp, github.com/hashicorp/go-rootcerts, github.com/hashicorp/go-secure-stdlib/parseutil, github.com/hashicorp/go-secure-stdlib/strutil, github.com/hashicorp/go-sockaddr, github.com/hashicorp/hcl, github.com/hashicorp/vault/api, github.com/hashicorp/vault/api/auth/approle, github.com/hashicorp/vault/api/auth/kubernetes, github.com/hashicorp/vault/api/auth/userpass, github.com/hashicorp/yamux, github.com/huandu/xstrings, github.com/inconshreveable/mousetrap, github.com/j-keck/arping, github.com/jaypipes/ghw, github.com/jaypipes/pcidb, github.com/jbenet/go-context, github.com/json-iterator/go, github.com/k8snetworkplumbingwg/network-attachment-definition-client, github.com/k8snetworkplumbingwg/sriovnet, github.com/kevinburke/ssh_config, github.com/klauspost/compress, github.com/klauspost/cpuid/v2, github.com/kubernetes-csi/csi-lib-utils, github.com/moby/spdystream, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/mxk/go-flowrate, github.com/nvidia/doca-platform, github.com/onsi/gomega, github.com/pjbgf/sha1cd, github.com/pmezard/go-difflib
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cniinstaller/main.go, cmd/dpf-kms-plugin/main.go, cmd/dpf-ovs-cni/main.go, cmd/dpfctl/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/doca-platform/blob/public-main/README.md
- README SHA: 3551bb26b0d4f72f2e099860d7968269c3c5d47d
- Manifests: Dockerfile, go.mod, Makefile, hack/docker/release-manifest/Dockerfile, hack/docker/tested-services-bom/Dockerfile, hack/tools/dpfdev/go.mod
- Sampled source files: cmd/cniinstaller/main.go, cmd/dpf-kms-plugin/main.go, cmd/dpf-ovs-cni/main.go, cmd/dpfctl/main.go
- Git tree state: captured
- Evidence fingerprint: c82092436a5ce3306f7395dd9f797068cdc5240723e20795a5d82613e069fd89

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
