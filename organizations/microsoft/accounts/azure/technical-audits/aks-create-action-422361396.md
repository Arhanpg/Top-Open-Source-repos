# Azure/aks-create-action

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/aks-create-action
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:45:28+00:00

## Project purpose

This action creates an Azure Kubernetes Service Cluster using Terraform

## Why this project is used

Github Action to create a Azure Kuberetes Service Cluster

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Go, Python, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/pulumi/pulumi-azure-native/sdk, github.com/pulumi/pulumi-azure/sdk/v4, github.com/pulumi/pulumi/sdk/v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, entrypoint.sh, setup.sh

## Setup and usage

- Example usage: uses: actions/aks_create_action@v1
- Example usage: CLUSTER_NAME: testCluster
- Example usage: RESOURCE_GROUP_NAME: newGroup
- Example usage: STORAGE_ACCOUNT_NAME: newgroup27941
- Example usage: STORAGE_CONTAINER_NAME: testclustertstate
- Example usage: STORAGE_ACCESS_KEY: ******
- Example usage: ARM_CLIENT_ID: ******
- Example usage: ARM_CLIENT_SECRET: ******

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/aks-create-action/blob/main/README.md
- README SHA: ac7976f04948a808256e03162067cd8a5472289f
- Manifests: Dockerfile, go.mod
- Sampled source files: main.go, entrypoint.sh, setup.sh
- Git tree state: captured
- Evidence fingerprint: 8182b8a6880d4721f237ad555cef6f439b92c93ea4d10901552b5ac0dc74299d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
