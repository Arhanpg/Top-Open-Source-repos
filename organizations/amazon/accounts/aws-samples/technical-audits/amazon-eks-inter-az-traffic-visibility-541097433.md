# aws-samples/amazon-eks-inter-az-traffic-visibility

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-inter-az-traffic-visibility
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:54:59+00:00

## Project purpose

The project implements an Amazon EKS Cross-AZ Pod to Pod network bytes visibility It is based on this (detailed) blog: https://aws.amazon.com/blogs/containers/getting-visibility-into-your-amazon-eks-cross-az-pod-to-pod-network-bytes/

## Why this project is used

The project implements an Amazon EKS Cross-AZ Pod to Pod network bytes visability It is based on this blog: https://aws.amazon.com/blogs/containers/getting-visibility-into-your-amazon-eks-cross-az-pod-to-pod-network-bytes/

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: attrs, aws-cdk, aws-cdk-asset-awscli-v1, aws-cdk-asset-kubectl-v20, aws-cdk-asset-node-proxy-agent-v6, aws-cdk-aws-glue-alpha, aws-cdk-aws-lambda-python-alpha, aws-cdk-lib, boto3, botocore, cachetools, cattrs, cdk-nag, certifi, charset-normalizer, constructs, google-auth, idna, importlib-resources, jmespath, jsii, kubernetes, oauthlib, publication, pyasn1, pyasn1-modules, python-dateutil, pyyaml, requests, requests-oauthlib, rsa, s3transfer, six, typeguard, typing-extensions, urllib3, websocket-client
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, athena_analyzer/__init__.py, athena_analyzer/glue_tables_columns.py, athena_analyzer/infrastructure.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-inter-az-traffic-visibility/blob/main/README.md
- README SHA: db51dea92e1f0f53606364ea123fe8d3793d9f2f
- Manifests: package.json, requirements.txt, pod_metadata_extractor/runtime/requirements.txt
- Sampled source files: app.py, athena_analyzer/__init__.py, athena_analyzer/glue_tables_columns.py, athena_analyzer/infrastructure.py
- Git tree state: captured
- Evidence fingerprint: eaeec90c60f0fde1e85c636160c00af673abfc00d5a12a2b0fb9f49841a424d4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
