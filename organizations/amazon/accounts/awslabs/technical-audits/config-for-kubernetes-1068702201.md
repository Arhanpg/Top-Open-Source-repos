# awslabs/config-for-kubernetes

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/config-for-kubernetes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:53:49+00:00

## Project purpose

> 📝 **Blog Post:** For a detailed walkthrough and use cases, see the AWS blog post: Extending AWS Config to Kubernetes resources in Amazon EKS

## Why this project is used

> 📝 **Blog Post:** For a detailed walkthrough and use cases, see the AWS blog post: Extending AWS Config to Kubernetes resources in Amazon EKS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloudformation-cli-python-lib, kubernetes
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: custom-resource-package/src/awscustom_eks_kubernetesresource/__init__.py, custom-resource-package/src/awscustom_eks_kubernetesresource/handlers.py, custom-resource-package/src/awscustom_eks_kubernetesresource/models.py, build.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: - The solution only works with EKS clusters that have API authentication mode enabled
- Limitations: - There are limits to the resources that can be recorded in AWS Config:
- Limitations: - Maximum size of each configuration item is 64KB as per the PutResourceConfig API.
- Limitations: - Maximum number of configuration items supported is 100,000. Meaning that you can record up to 100,000 resources per account per region (regardless of how many EKS clusters you have deployed.).

## Evidence and provenance

- README: https://github.com/awslabs/config-for-kubernetes/blob/main/README.md
- README SHA: 18486653088b241640f8968666ca3344a773d376
- Manifests: custom-resource-package/requirements.txt, source/functions/discover_resources/requirements.txt
- Sampled source files: custom-resource-package/src/awscustom_eks_kubernetesresource/models.py, build.sh
- Git tree state: captured
- Evidence fingerprint: 11c25617634099968132120ca7c7d16cae0916661aee7667edeb813485f78d45

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
