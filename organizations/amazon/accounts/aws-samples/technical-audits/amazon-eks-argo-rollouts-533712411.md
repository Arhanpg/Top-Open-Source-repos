# aws-samples/amazon-eks-argo-rollouts

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-argo-rollouts
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:36:48+00:00

## Project purpose

For simplicity, we will not cover basics of best practices when deploying resources via Terraform. Please see check this link for remote state management.

## Why this project is used

Sample code for blue/green and canary deployments on Amazon EKS using AWS App Mesh/Istio and Argo Rollouts

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask-API, flask
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/v1/demo-app/app.py, app/v2-fix/demo-app/app.py, app/v2/demo-app/app.py, app/v1/demo-app/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-argo-rollouts/blob/main/README.md
- README SHA: 968f0554d09d565b1e8d76a0c4cd992564adb14d
- Manifests: app/v1/demo-app/Dockerfile, app/v1/demo-app/requirements.txt, app/v2-fix/demo-app/Dockerfile, app/v2-fix/demo-app/requirements.txt, app/v2/demo-app/Dockerfile, app/v2/demo-app/requirements.txt
- Sampled source files: app/v1/demo-app/app.py, app/v2-fix/demo-app/app.py, app/v2/demo-app/app.py, app/v1/demo-app/__init__.py
- Git tree state: captured
- Evidence fingerprint: 6d5263df628b7d1492d4a5e7e4381788c6057c7697d43fa5d2dfac5e59d58bcb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
