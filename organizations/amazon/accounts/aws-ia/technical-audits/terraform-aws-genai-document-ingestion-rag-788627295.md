# aws-ia/terraform-aws-genai-document-ingestion-rag

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-genai-document-ingestion-rag
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:16:11+00:00

## Project purpose

---

## Why this project is used

RAG ingestion pipeline module with Amazon OpenSearch and Bedrock

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-lambda-powertools, aws-xray-sdk, langchain, langchain-community, pypdf, redis, requests, requests-aws4auth, urllib3
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/__init__.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/base/__init__.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/base/base.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/bedrock/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: When you build systems on AWS infrastructure, security responsibilities are shared between you and AWS. This shared responsibility model reduces your operational burden because AWS operates, manages, and controls the components including the host operating system, virtualization layer, and physical security of the facilities in which the services o
- Security: This module requires you to provide an existing Amazon Cognito User Pool and a provisioned Amazon OpenSearch cluster. Please refer to the official documentation on best practices to secure those services:
- Security: - Amazon OpenSearch Service
- Security: Optionnaly, you can provide existing resources to the constructs (marked optional in the module pattern props). If you chose to do so, please refer to the official documentation on best practices to secure each service:
- Security: - Amazon Simple Storage Service
- Security: - AWS Secrets Manager
- Security: If you grant access to a user to your account where this module is deployed, this user may access information stored by the module (Amazon Simple Storage Service buckets, Amazon OpenSearch cluster, Amazon CloudWatch logs). To help secure your AWS resources, please follow the best practices for AWS Identity and Access Management (IAM).
- Security: AWS CloudTrail provides a number of security features to consider as you develop and implement your own security policies. Please follow the related best practices through the official documentation.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-genai-document-ingestion-rag/blob/main/README.md
- README SHA: 90ecb3763b92f8264c0c50d3f8eb7e8889892e44
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, lambda/summarization/document_reader/Dockerfile, lambda/summarization/document_reader/requirements.txt, lambda/summarization/input_validator/Dockerfile
- Sampled source files: lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/__init__.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/base/__init__.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/base/base.py, lambda/aws-qa-appsync-opensearch/question_answering/src/adapters/bedrock/__init__.py
- Git tree state: captured
- Evidence fingerprint: e19c265848a788dcef96be59d7677ef9645d462a8a6534daf17a49939b612345

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
