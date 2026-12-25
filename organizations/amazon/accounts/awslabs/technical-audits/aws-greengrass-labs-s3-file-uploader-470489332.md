# awslabs/aws-greengrass-labs-s3-file-uploader

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-s3-file-uploader
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:44:33+00:00

## Project purpose

This component monitors a directory for new files, upload them to S3 and delete them upon successful upload. For the upload to S3, aws-greengrass-labs-s3-file-uploader uses greengrass stream manager. Asyncio is used to monitor concurrently the directory and the stream manager status stream.

## Why this project is used

This component monitors a directory for new files, upload them to S3 and delete them upon successful upload. For the upload to S3, aws-greengrass-labs-s3-file-uploader uses greengrass stream manager. Asyncio is used to monitor concurrently the directory and the stream manager status stream.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: stream-manager
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, src/__init__.py, src/DirectoryUploader.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-s3-file-uploader/blob/main/README.md
- README SHA: daa8fab309cb38392c730f81c8d0215cdbdf4754
- Manifests: requirements.txt
- Sampled source files: main.py, src/__init__.py, src/DirectoryUploader.py
- Git tree state: captured
- Evidence fingerprint: 0ee0581b391330713d08543427d14fcd4bdb4c9bce97f70c003f4f2e841f2316

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
