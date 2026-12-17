# amazon-archives/video-frame-based-analysis

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/video-frame-based-analysis
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:24:58+00:00

## Project purpose

In 2017, Frame-based Analysis for Your Videos was launched to help AWS customers more easily search, query, and analyze their video libraries. In 2018, AWS launched the Media Analysis Solution a new and improved solution that uses serverless, AWS-native artificial intelligence services to automatically extract valuable metadata from media files. We encourage customers to migrate to the Media Analysis Solution for future updates and new features.

## Why this project is used

A cloud service that perform facial analysis, object detection and face searches on videos. - Now found at https://github.com/awslabs/media-analysis-solution

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/build-s3-dist.sh, source/01-PreProcessService/install.sh, source/01-PreProcessService/opt/video-frame-based-analysis/preprocess-service.sh, source/01-SVBP_rekognition_core/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/video-frame-based-analysis/blob/master/README.md
- README SHA: 5e5e3d8a6af1580368ed63535baa28a6d9c5a9d2
- Manifests: source/setup.py, source/05-RVA_process_dynamodbstream_function/requirements.txt, source/06-RVA_process_photos_function/requirements.txt
- Sampled source files: deployment/build-s3-dist.sh, source/01-PreProcessService/install.sh, source/01-PreProcessService/opt/video-frame-based-analysis/preprocess-service.sh, source/01-SVBP_rekognition_core/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 392d233b1964e2c27eb57f26a454d146f28f140adfc895754db376babb4281a6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
