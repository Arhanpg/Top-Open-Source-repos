# google/blue-green-deployment-controller

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/blue-green-deployment-controller
- Default branch: kubebuilder
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:07:31+00:00

## Project purpose

**This is not an official Google product**

## Why this project is used

A basic blue-green deployment custom controller

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/controller-manager/main.go, pkg/apis/controller/doc.go, pkg/apis/controller/v1alpha1/bluegreendeployment_types.go, pkg/apis/controller/v1alpha1/bluegreendeployment_types_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * When a ReplicaSet is deleted manually, the controller will not respawn it and this will break the mechanism.

## Evidence and provenance

- README: https://github.com/google/blue-green-deployment-controller/blob/kubebuilder/README.md
- README SHA: 98937482e6f469e5d3b8f6a995b9cd3e1cf2aff4
- Manifests: vendor/google.golang.org/grpc/Makefile, vendor/gopkg.in/mgo.v2/Makefile, vendor/gopkg.in/yaml.v2/go.mod, vendor/bitbucket.org/ww/goautoneg/Makefile, vendor/cloud.google.com/go/firestore/Makefile, vendor/cloud.google.com/go/rpcreplay/Makefile
- Sampled source files: cmd/controller-manager/main.go, pkg/apis/controller/doc.go, pkg/apis/controller/v1alpha1/bluegreendeployment_types.go, pkg/apis/controller/v1alpha1/bluegreendeployment_types_test.go
- Git tree state: captured
- Evidence fingerprint: cdfc7e5279148e9bf674712324df47cdee19d9c01cde4203716b79a532f5fa48

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
