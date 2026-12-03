# aws-samples/Sales-Opportunity-Classifier-with-Amazon-Bedrock

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Sales-Opportunity-Classifier-with-Amazon-Bedrock
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:47:11+00:00

## Project purpose

This project implements an automated pipeline for processing Salesforce opportunties using Amazon Bedrock. It uses AWS CDK for infrastructure as code, allowing easy deployment and management of the required AWS resources.

## Why this project is used

This project implements an automated pipeline for processing Salesforce opportunties using Amazon Bedrock. It uses AWS CDK for infrastructure as code, allowing easy deployment and management of the required AWS resources.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, constructs
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, lambda/lambda_function.py, sagemaker_s3_pipeline_stack.py, sfdc_categorizer/__init__.py

## Setup and usage

- Usage: 1. Upload your SFDC data (in .xlsx format) to the created S3 bucket.
- Usage: 2. The Lambda function will automatically trigger and start the SageMaker notebook instance if it's not already running.
- Usage: 3. The SageMaker notebook will process the data. You can monitor the progress in the SageMaker console.
- Usage: 4. Results will be saved back to the S3 bucket, with each opportunity tagged with their respective category.
- Usage: 5. The notebook instance will automatically shut down after 10 minutes of inactivity.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/Sales-Opportunity-Classifier-with-Amazon-Bedrock/blob/main/README.md
- README SHA: e0cffd400c4c3d5df52fcb67e9111e0c15584c32
- Manifests: requirements.txt
- Sampled source files: app.py, lambda/lambda_function.py, sagemaker_s3_pipeline_stack.py
- Git tree state: captured
- Evidence fingerprint: a5df7150ec5def8ce490e3e2808881c51a3513b2c46102ca60c03baf2b5c230f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
