# aws-solutions/mlops-workload-orchestrator

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/mlops-workload-orchestrator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:03:42+00:00

## Project purpose

As of 06/10/2025, The MLOps Workload Orchestrator solution has been deprecated and will not be receiving any additional features or updates. We encourage customers to explore using Amazon SageMaker Unified Studio to manage their ML workloads.

## Why this project is used

The MLOps Workload Orchestrator solution helps you streamline and enforce architecture best practices for machine learning (ML) model productionization. This solution is an extendable framework that provides a standard interface for managing ML pipelines for AWS ML services and third-party services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, aws-cdk.aws-servicecatalogappregistry-alpha, aws-solutions-constructs.aws-apigateway-lambda, aws-solutions-constructs.aws-lambda-sagemakerendpoint, aws-solutions-constructs.core, constructs, crhelper, fs, requests, urllib3
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/infrastructure/lib/blueprints/lambdas/batch_transform/main.py, source/infrastructure/lib/blueprints/lambdas/create_baseline_job/main.py, source/infrastructure/lib/blueprints/lambdas/create_model_training_job/main.py, source/infrastructure/lib/blueprints/lambdas/create_sagemaker_autopilot_job/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/mlops-workload-orchestrator/blob/main/README.md
- README SHA: ef10dae3a9c0bb5005f1204d82bf7a7ac2850a75
- Manifests: source/requirements.txt, deployment/cdk-solution-helper/package.json, source/lambdas/custom_resource/requirements.txt, source/lambdas/custom_resource/setup.py, source/lambdas/pipeline_orchestration/setup.py, source/lambdas/solution_helper/requirements.txt
- Sampled source files: source/infrastructure/lib/blueprints/lambdas/batch_transform/main.py, source/infrastructure/lib/blueprints/lambdas/create_baseline_job/main.py, source/infrastructure/lib/blueprints/lambdas/create_model_training_job/main.py, source/infrastructure/lib/blueprints/lambdas/create_sagemaker_autopilot_job/main.py
- Git tree state: captured
- Evidence fingerprint: 618349e79fc331f0a854b5c687e4d4e1339f978db66ce0b309abfa78c44efad1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
