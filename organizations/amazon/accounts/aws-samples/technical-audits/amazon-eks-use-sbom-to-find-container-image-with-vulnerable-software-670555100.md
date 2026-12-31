# aws-samples/amazon-eks-use-sbom-to-find-container-image-with-vulnerable-software

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-use-sbom-to-find-container-image-with-vulnerable-software
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:53:41+00:00

## Project purpose

This repository contains Terraform code and artifacts for a solution to generate Software Bill of Materials (SBOM) for container images in Amazon Elastic Container Registry (Amazon ECR) and analyze SBOM data using Amazon Athena to identify container images running on Amazon Elastic Kubernetes Service (Amazon EKS) clusters that contain vulnerable software components.

## Why this project is used

This repo hosts Terraform code for generating and analyzing Software Bill of Materials (SBOM) for Amazon ECR images. It helps identify Amazon EKS images with vulnerable software components using Amazon Athena.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, boto3, botocore, cachetools, certifi, charset-normalizer, google-auth, idna, jmespath, kubernetes, oauthlib, pyasn1, pyasn1-modules, python-dateutil, requests, requests-oauthlib, rsa, s3transfer, six, urllib3, websocket-client
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: eks-image-discovery/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-use-sbom-to-find-container-image-with-vulnerable-software/blob/main/README.md
- README SHA: 5b1ae051adebc58c216a1baa56122d27a5266ffe
- Manifests: eks-image-discovery/Dockerfile, eks-image-discovery/requirements.txt
- Sampled source files: eks-image-discovery/main.py
- Git tree state: captured
- Evidence fingerprint: 02f11bb379053a95c2ebe8595a26b1c2226063791db4f9ed01215ac3a8b39d63

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
