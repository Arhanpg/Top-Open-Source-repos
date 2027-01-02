# aws-samples/amazon-healthlake-dicom-extension

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-healthlake-dicom-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:31:20+00:00

## Project purpose

No warranty is implied in this project.

## Why this project is used

No warranty is implied in this project.

## Core features

- An extension for Amazon HealthLake (AHL) that simplifies managing medical imaging data (in DICOM format). With this service, AHL becomes a unified, searchable d: An extension for Amazon HealthLake (AHL) that simplifies managing medical imaging data (in DICOM format). With this service, AHL becomes a unified, searchable datastore for analtyics across disparate data modalities.
  - Evidence: README.md#Key project features:
- For each medical imaging Study, a FHIR ImagingStudy resource is created and stored to an AHL Data Store. The ImagingStudy resource contains selected meta-data f: For each medical imaging Study, a FHIR ImagingStudy resource is created and stored to an AHL Data Store. The ImagingStudy resource contains selected meta-data for the study, series, and details of each SOP instance.
  - Evidence: README.md#Key project features:
- DICOM objects remain unchanged on Amazon S3.: DICOM objects remain unchanged on Amazon S3.
  - Evidence: README.md#Key project features:
- Downstream analytics can consume the metadata in the FHIR resource and/or link back to the DICOM SOP instances on S3 (for tasks that require the pixel data, lik: Downstream analytics can consume the metadata in the FHIR resource and/or link back to the DICOM SOP instances on S3 (for tasks that require the pixel data, like computer vision).
  - Evidence: README.md#Key project features:
- This project is able to process large DICOM files, and operate at high study volumes.: This project is able to process large DICOM files, and operate at high study volumes.
  - Evidence: README.md#Key project features:
- The design is simple, extensible, and adaptable to the requirements of your project.: The design is simple, extensible, and adaptable to the requirements of your project.
  - Evidence: README.md#Key project features:
- This project is implemented with the Amazon CDK for Python.: This project is implemented with the Amazon CDK for Python.
  - Evidence: README.md#Key project features:

## Technology stack

- Languages: Python, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: attrs, aws-cdk.assertions, aws-cdk.assets, aws-cdk.aws-acmpca, aws-cdk.aws-apigateway, aws-cdk.aws-applicationautoscaling, aws-cdk.aws-autoscaling-common, aws-cdk.aws-certificatemanager, aws-cdk.aws-cloudformation, aws-cdk.aws-cloudfront, aws-cdk.aws-cloudwatch, aws-cdk.aws-codeguruprofiler, aws-cdk.aws-codestarnotifications, aws-cdk.aws-cognito, aws-cdk.aws-dynamodb, aws-cdk.aws-ec2, aws-cdk.aws-ecr, aws-cdk.aws-ecr-assets, aws-cdk.aws-efs, aws-cdk.aws-elasticloadbalancingv2, aws-cdk.aws-events, aws-cdk.aws-iam, aws-cdk.aws-kinesis, aws-cdk.aws-kms, aws-cdk.aws-lambda, aws-cdk.aws-lambda-event-sources, aws-cdk.aws-lambda-python, aws-cdk.aws-logs, aws-cdk.aws-route53, aws-cdk.aws-s3, aws-cdk.aws-s3-assets, aws-cdk.aws-s3-notifications, aws-cdk.aws-sam, aws-cdk.aws-secretsmanager, aws-cdk.aws-signer, aws-cdk.aws-sns, aws-cdk.aws-sns-subscriptions, aws-cdk.aws-sqs, aws-cdk.aws-ssm, aws-cdk.aws-stepfunctions, aws-cdk.cloud-assembly-schema, aws-cdk.core, aws-cdk.custom-resources, aws-cdk.cx-api, aws-cdk.region-info, cattrs, constructs, iniconfig, jsii, packaging, pluggy, publication, py, pydicom, pyparsing, pytest, python-dateutil, requests, six, toml, typing_extensions
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, dicom_ahl/study_stack.py, lambdas/__init__.py, lambdas/aggregator.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-healthlake-dicom-extension/blob/main/README.md
- README SHA: 7aab6f22e6d3729000c15b234de5f464036dfa67
- Manifests: requirements.txt, setup.py, lambdas/requirements.txt
- Sampled source files: app.py, dicom_ahl/study_stack.py, lambdas/aggregator.py
- Git tree state: captured
- Evidence fingerprint: cfa4877eeb60429c6113ef768ecd5c13e46fe458685f4a840575130d13b0b9b3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
