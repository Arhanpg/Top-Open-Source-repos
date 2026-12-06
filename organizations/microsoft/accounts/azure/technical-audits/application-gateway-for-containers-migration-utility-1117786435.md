# Azure/Application-Gateway-for-Containers-Migration-Utility

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Application-Gateway-for-Containers-Migration-Utility
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:16:33+00:00

## Project purpose

A CLI utility for migrating Kubernetes Ingress resources from **Application Gateway Ingress Controller (AGIC)** or **NGINX Ingress Controller** to **Azure Application Gateway for Containers** using Gateway API.

## Why this project is used

Migrates Kubernetes Ingress and implementation specific changes to Gateway API for Application Gateway for Containers

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/application-gateway-kubernetes-ingress, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonname, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-test/deep, github.com/google/gnostic-models, github.com/google/uuid, github.com/json-iterator/go, github.com/kubernetes-sigs/ingress2gateway, github.com/lmittmann/tint, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/spf13/pflag, github.com/urfave/cli/v3, github.com/x448/float16, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/gateway-api, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, cmd/main_test.go, aggregation/aggregation.go, aggregation/aggregation_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Build for all platforms: This creates binaries in the bin/ directory for:
- Build for all platforms: - Linux (amd64, arm64)
- Build for all platforms: - macOS (amd64, arm64)
- Build for all platforms: - Windows (amd64, arm64)

## Evidence and provenance

- README: https://github.com/Azure/Application-Gateway-for-Containers-Migration-Utility/blob/main/README.md
- README SHA: ee2fc1bf48ede73419249bcfee52664de28a3161
- Manifests: go.mod
- Sampled source files: cmd/main.go, cmd/main_test.go, aggregation/aggregation.go, aggregation/aggregation_test.go
- Git tree state: captured
- Evidence fingerprint: e672dad18e71b112d137f39659512013dd0d08000737ac3e491fa87aa875cbb6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
