# amazon-archives/aws-service-catalog-validation-pipeline

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-service-catalog-validation-pipeline
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:40:44+00:00

## Project purpose

Usage -----

## Why this project is used

WARNING- This package is no longer supported and will be replaced in the near future. An automated CI/CD Pipeline solution to help accelerate AWS Service Catalog development, and automatically validate templates in adherence to strict and customizable governance rules.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: awsclients, cfnpipeline, crhelper, logger, pyyaml
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/lambda_functions/lib/awsclients/__init__.py, code/lambda_functions/lib/awsclients/awsclients.py, code/lambda_functions/lib/cfnpipeline/__init__.py, code/lambda_functions/lib/cfnpipeline/cfnpipeline.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-service-catalog-validation-pipeline/blob/master/README.md
- README SHA: 5408a296cb17703ca9501b93ac0c0dfe3e5da218
- Manifests: setup.py, code/lambda_functions/ami_check/requirements.txt, code/lambda_functions/anon_reporting/requirements.txt, code/lambda_functions/cleanup_on_stack_delete/requirements.txt, code/lambda_functions/deploy_to_s3/requirements.txt, code/lambda_functions/email_notification/requirements.txt
- Sampled source files: code/lambda_functions/lib/awsclients/__init__.py, code/lambda_functions/lib/awsclients/awsclients.py, code/lambda_functions/lib/cfnpipeline/__init__.py, code/lambda_functions/lib/cfnpipeline/cfnpipeline.py
- Git tree state: captured
- Evidence fingerprint: 6de16396c2c15223128bb8bb085f140ee1a46d8a4732b24c310b0de6156f686b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
