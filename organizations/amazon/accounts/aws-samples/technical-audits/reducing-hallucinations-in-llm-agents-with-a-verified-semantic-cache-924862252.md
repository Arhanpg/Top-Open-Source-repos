# aws-samples/Reducing-Hallucinations-in-LLM-Agents-with-a-Verified-Semantic-Cache

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Reducing-Hallucinations-in-LLM-Agents-with-a-Verified-Semantic-Cache
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:35:11+00:00

## Project purpose

This repository contains sample code demonstrating how to implement a verified semantic cache using Amazon Bedrock Knowledge Bases to prevent hallucinations in Large Language Model (LLM) responses while improving latency and reducing costs.

## Why this project is used

This repository contains sample code demonstrating how to implement a verified semantic cache using Amazon Bedrock Knowledge Bases to prevent hallucinations in Large Language Model (LLM) responses while improving latency and reducing costs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: awscli, boto3, botocore, iprogress, ipywidgets, opensearch-py, retrying
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agent.py, knowledge_base.py

## Setup and usage

- Getting Started: 1. Clone this repository.
- Getting Started: git clone https://github.com/aws-samples/Reducing-Hallucinations-in-LLM-Agents-with-a-Verified-Semantic-Cache.git && cd Reducing-Hallucinations-in-LLM-Agents-with-a-Verified-Semantic-Cache
- Getting Started: 2. Deploy the provided AWS CloudFormation template to setup an Amazon SageMaker notebook.
- Getting Started: aws cloudformation deploy \
- Getting Started: --template-file ./sagemaker_notebook.yaml \
- Getting Started: --stack-name ReducingHallucinationsDemoStack \
- Getting Started: --capabilities CAPABILITY_NAMED_IAM
- Getting Started: 3. Navigate to the Amazon SageMaker AI console (https://console.aws.amazon.com/sagemaker), and click on "Notebooks."

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/Reducing-Hallucinations-in-LLM-Agents-with-a-Verified-Semantic-Cache/blob/main/README.md
- README SHA: 8ff8cba110773a905ace1518ea42241530d4a93f
- Manifests: requirements.txt
- Sampled source files: agent.py, knowledge_base.py
- Git tree state: captured
- Evidence fingerprint: 53f2249085cf11470b68a65c1a9de4e08834c758300494c447d5a76030f89818

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
