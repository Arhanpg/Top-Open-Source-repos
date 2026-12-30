# aws-samples/amazon-eks-running-webassembly

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-running-webassembly
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:59:10+00:00

## Project purpose

This repository contains code for building custom Amazon EKS AMIs using HashiCorp Packer. The AMIs include necessary binaries and configurations to enable you to run WebAssembly workloads in an EKS cluster and are based on Amazon Linux 2023. The runtimes used in the AMIs are Spin and WasmEdge. The respective containerd-shims are used for both runtimes. Deploying the cluster is done using Hashicorp Terraform. After the cluster is created, RuntimeClasses and example workloads are deployed to the cluster.

## Why this project is used

Run WebAssembly workloads on Amazon EKS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell, Dockerfile, Rust, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: hyper_wasi, tokio_wasi
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packer/scripts/cleanup.sh, packer/scripts/wasm-runtimes.sh, packer/templates/wasm-init.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- 🔒 Security: For security issues or concerns, please do not open an issue or pull request on GitHub. Please report any suspected or confirmed security issues to AWS Security https://aws.amazon.com/security/vulnerability-reporting/

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-running-webassembly/blob/main/README.md
- README SHA: c7630d134c0f2f4d59606d766a92de2076306cb4
- Manifests: build/hello-world/Cargo.toml, build/hello-world/Dockerfile, build/microservice-demo/Dockerfile
- Sampled source files: packer/scripts/cleanup.sh, packer/scripts/wasm-runtimes.sh, packer/templates/wasm-init.sh
- Git tree state: captured
- Evidence fingerprint: aa674b9d4b93a4bc76f681a487a4644dea7ff21dbe0ecee8d0fc137905c2f366

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
