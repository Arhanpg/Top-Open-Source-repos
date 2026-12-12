# aws-ia/terraform-aws-control_tower_account_factory

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-control_tower_account_factory
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:54:36+00:00

## Project purpose

AWS Control Tower Account Factory for Terraform (AFT) follows a GitOps model to automate the processes of account provisioning and account updating in AWS Control Tower. You'll create an *account request* Terraform file, which provides the necessary input that triggers the AFT workflow for account provisioning.

## Why this project is used

AWS Control Tower Account Factory

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Smarty, Shell, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, certifi, jsonschema, requests, urllib3
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/aft_lambda/__init__.py, src/aft_lambda/aft_account_provisioning_framework/__init__.py, src/aft_lambda/aft_account_provisioning_framework/aft_account_provisioning_framework_account_metadata_ssm.py

## Setup and usage

- Getting started: This guide is intended for administrators of AWS Control Tower environments who wish to set up Account Factory for Terraform (AFT) in their environment. It describes how to set up an Account Factory for Terraform (AFT) environment with a new, dedicated AFT management account. This guide follows the deployment steps outlined in Deploy AWS Control To

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-control_tower_account_factory/blob/main/README.md
- README SHA: c4ac6502646d70f59475e2bd7c1762057ab6e160
- Manifests: sources/aft-lambda-layer/pyproject.toml, sources/aft-lambda-layer/setup.py, examples/multiple-regions-customization/multiple-regions/api_helpers/python/requirements.txt, sources/aft-customizations-repos/aft-global-customizations/api_helpers/python/requirements.txt, sources/aft-customizations-repos/aft-account-customizations/ACCOUNT_TEMPLATE/api_helpers/python/requirements.txt
- Sampled source files: src/__init__.py, src/aft_lambda/__init__.py, src/aft_lambda/aft_account_provisioning_framework/__init__.py, src/aft_lambda/aft_account_provisioning_framework/aft_account_provisioning_framework_account_metadata_ssm.py
- Git tree state: captured
- Evidence fingerprint: c922cf1c6ac33c167e7ed4b056eb76ba34949401cc059be7724fb24c0e8cff9c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
