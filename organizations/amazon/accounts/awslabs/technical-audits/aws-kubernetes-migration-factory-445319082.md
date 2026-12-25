# awslabs/aws-kubernetes-migration-factory

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-kubernetes-migration-factory
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:16:20+00:00

## Project purpose

Kubernetes Migrations Factory (KMF) is a tool developed for migrating Kubernetes workloads to Amazon EKS. KMF is written in Golang and offers command line interface. The Kubernetes Migration Factory solution is an orchestration platform for migrating containers to Amazon EKS at scale. It is designed to coordinate and automate many of the manual processes, eliminating human error and speeding migration phases down to minutes from weeks of planning and data collection. With just a few inputs provided to the KMF command line interface(CLI), customers will be able to set, launch, and track the migration plan for their current container platform configuration into Amazon EKS. This solution is able to scan the source platform and generate a blueprint of the running workload. After the scan is done, you can also see list of all the Kubernetes resources that will be created onthe destination. Th

## Why this project is used

Kubernetes Migrations Factory (KMF) is a tool developed for migrating Kubernetes workloads to Amazon EKS. KMF is written in Golang and offers command line interface. The Kubernetes Migration Factory solution is an orchestration platform for migrating containers to Amazon EKS at scale. It is designed to coordinate and automate many of the manual processes, eliminating human error and speeding migration phases down to minutes from weeks of planning and data collection. With just a few inputs provided to the KMF command line interface(CLI), customers will be able to set, launch, and track the migration plan for their current container platform configuration into Amazon EKS. This solution is able to scan the source platform and generate a blueprint of the running workload. After the scan is done, you can also see list of all the Kubernetes resources that will be created onthe destination. Th

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/bigkevmcd/go-configparser, github.com/ghodss/yaml, github.com/gofrs/flock, github.com/pkg/errors, gopkg.in/yaml.v2, gopkg.in/yaml.v3, helm.sh/helm/v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, app/cluster/cluster.go, app/resource/resource.go, app/source/aks/aks.go

## Setup and usage

No setup information established.

## Limitations and caveats

- **Limitations:**: (1) Currently KMF supports migrating Kubernetes resources running on Google Kubernetes Engine (GKE) to Amazon EKS. However, slight changes to the code should allow you to use it for any other Kubernetes source.
- **Limitations:**: (2) KMF supports only Kubernetes resources migration, but not the data.

## Evidence and provenance

- README: https://github.com/awslabs/aws-kubernetes-migration-factory/blob/main/README.md
- README SHA: 6fa8e9e9a0a6f2ef357853bd5d620fce627f29eb
- Manifests: go.mod
- Sampled source files: main.go, app/cluster/cluster.go, app/resource/resource.go, app/source/aks/aks.go
- Git tree state: captured
- Evidence fingerprint: f3d1ffb106ee889635deff7a8e8cacb23e95272bfc4d12bbc060ce976f3d6a8b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
