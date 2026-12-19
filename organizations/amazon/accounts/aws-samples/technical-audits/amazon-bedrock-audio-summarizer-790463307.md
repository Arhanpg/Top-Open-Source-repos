# aws-samples/amazon-bedrock-audio-summarizer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-audio-summarizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:51:49+00:00

## Project purpose

This project provides an automated way to transcribe and summarize audio files using AWS. We use Amazon S3, AWS Lambda, Amazon Transcribe, and Amazon Bedrock (with Claude 3 Sonnet), to create text transcripts and summaries from uploaded audio recordings.

## Why this project is used

An automated way to transcribe and summarize media files using Amazon S3, AWS Lambda, Amazon Transcribe, and Amazon Bedrock.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, constructs
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, lambda/eventbridge-bedrock-inference/lambda_function.py, lambda/s3-trigger-transcribe/lambda_function.py, summarizer/__init__.py

## Setup and usage

- Quickstart: This project is written in Python, and uses the AWS CLI and AWS Cloud Development Kit (CDK) to deploy infrastructure. By deploying the architecture and running this process, you may incur charges to your AWS account.

## Limitations and caveats

- Known issues: - :bug: Audio filenames that include spaces and special characters fail to kick-off transcription and summarization jobs.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-audio-summarizer/blob/main/README.md
- README SHA: 4d56d865c3366f4e7c082f9b32de4d75e7cb12d1
- Manifests: requirements.txt
- Sampled source files: app.py, lambda/eventbridge-bedrock-inference/lambda_function.py, lambda/s3-trigger-transcribe/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: d1711ba35f2d2ea4de847700a0e74207a6b0ec1ebbc540313ce8164a2e68c5d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
