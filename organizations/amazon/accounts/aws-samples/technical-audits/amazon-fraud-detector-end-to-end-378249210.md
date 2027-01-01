# aws-samples/amazon-fraud-detector-end-to-end

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-fraud-detector-end-to-end
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:17:31+00:00

## Project purpose

Amazon Fraud Detector is a fully managed service that makes it easy to identify potentially fraudulent online activities such as online payment fraud and the creation of fake accounts. This repository contains a collection of example Jupyter notebooks that interact with the Amazon Fraud Detector APIs and makes use of Amazon SageMaker Data Wrangler, Amazon Sagemaker Feature Store, and Amazon SageMaker Pipelines to-

## Why this project is used

Sample datasets and code for operationalizing Amazon Fraud Detector using SageMaker DataWrangler, Feature Store, and Pipelines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: data_profiler.py, scripts/activate_afd.py, scripts/create_dataset.py, scripts/setup_detector.py

## Setup and usage

- Getting Started: In order to be able to execute all the Jupyter Notebooks in this sample, we will first need to create a SageMaker Studio domain. The CloudFormation template to create the SageMaker Studio domain and all the related resources, such as IAM Roles, S3 Bucket etc. is included under the /dist directory. Follow the steps below to create the CloudFormation
- Getting Started: > :warning: Your AWS account **must have a default VPC** for this CloudFormation template to work.
- Getting Started: > Your AWS account may also incur some nominal charges for SageMaker Studio domain. Amazon SageMaker is free to try as part of AWS Free Tier. For pricing details of SageMaker Studio refer the Amazon SageMaker pricing page. Your AWS account may will also incur Amazon Fraud Detector charges. Amazon Fraud Detector is free to use for the first 2 months
- Getting Started: * Navigate to AWS Console
- Getting Started: * Search for CloudFormation in the "Services" search bar
- Getting Started: * Once in the CloudFormation console, click on the "Create Stack" button (use the "With new resources option")
- Getting Started: * In the "Create Stack" wizard, chose "Template is ready", then select "Upload a template file"
- Getting Started: * Upload the provided yaml file, click "Next"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-fraud-detector-end-to-end/blob/main/README.md
- README SHA: f45f75bb35ee6eaabe258bca3149e1158ff8b200
- Manifests: Dockerfile
- Sampled source files: data_profiler.py, scripts/activate_afd.py, scripts/create_dataset.py, scripts/setup_detector.py
- Git tree state: captured
- Evidence fingerprint: e75a2ab715844650e4a0ac260b2ef4da127a4603fbc21be22bc555ee0237f082

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
