# aws-samples/amazon-eks-multitenancy-with-loft-virtualcluster

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-multitenancy-with-loft-virtualcluster
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:52:51+00:00

## Project purpose

vCluster is a Kubernetes-native solution that allows you to create fully functional virtual Kubernetes clusters inside regular Kubernetes namespaces. Each virtual cluster has its own API server, control plane, and data store, providing strong isolation and multi-tenancy on top of a shared underlying Kubernetes cluster.

## Why this project is used

vCluster is a Kubernetes-native solution that allows you to create fully functional virtual Kubernetes clusters inside regular Kubernetes namespaces. Each virtual cluster has its own API server, control plane, and data store, providing strong isolation and multi-tenancy on top of a shared underlying Kubernetes cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: fastapi, pydantic, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/product/_src/productApi.py, app/sale/_src/saleApi.py, automation/vars/set_pod_vars.sh, cleanup/cleanup.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-multitenancy-with-loft-virtualcluster/blob/main/README.md
- README SHA: cf00f37558a18c152ec29d2e1f7481f49c7bf83a
- Manifests: app/product/Dockerfile, app/product/requirements.txt, app/sale/Dockerfile, app/sale/requirements.txt
- Sampled source files: app/product/_src/productApi.py, app/sale/_src/saleApi.py, automation/vars/set_pod_vars.sh, cleanup/cleanup.sh
- Git tree state: captured
- Evidence fingerprint: f0307aa8def62a89b790005ae1c8145fcaf294b8304a8e1fa677092ebed81c59

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
