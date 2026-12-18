# aws-samples/amazon-api-gateway-mutating-webhook-for-k8

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-api-gateway-mutating-webhook-for-k8
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:32:49+00:00

## Project purpose

This demo project is intended to illustrate how to use Amazon API Gateway and AWS Lambda to set up an HTTP service, then been integrated with Kubernetes as admission webhooks to receive admission requests and mutate or validate Kubernetes resources dynamically. Particularly this project will setup a mutating webhook to modify the docker image path in K8S Pod after the deployment been submitted to K8S API server and before it's been persisted in etcd.

## Why this project is used

AWS API Gateway as K8S mutating webhook to modify in K8S Pod automatically

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-api-gateway-mutating-webhook-for-k8/blob/master/README.md
- README SHA: da435d0365167b662102d5427eb149d02b5d37a7
- Manifests: none
- Sampled source files: lambda_function.py
- Git tree state: captured
- Evidence fingerprint: da75fb345e83ce40dc9014d2f9debd8388f60f168e2e04ba639b454e8cc16071

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
