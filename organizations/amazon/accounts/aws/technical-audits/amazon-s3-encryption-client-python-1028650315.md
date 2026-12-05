# aws/amazon-s3-encryption-client-python

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-s3-encryption-client-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:19:34+00:00

## Project purpose

This library provides an S3 client that supports client-side encryption. For more information and detailed instructions for how to use this library, refer to the Amazon S3 Encryption Client Developer Guide.

## Why this project is used

Client-side encryption for S3 using the boto3 SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, C++, Ruby, PHP, C#, Go, Makefile, HTML, CSS, TypeScript, Smithy, CMake, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, attrs, aws-cdk, aws-cdk-lib, black, boto3, constructs, cryptography, isort, jest, pytest, ruff, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: CMake configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: test-server/python-v4-server/src/main.py, test-server/cpp-v2-transition-server/main.cpp, test-server/cpp-v3-server/main.cpp, test-server/go-v3-transition-server/main.go

## Setup and usage

- Getting Started: Requires Python 3.10 or greater. An AWS account is required; standard S3 and KMS charges apply.
- Getting Started: The S3 Encryption Client wraps a standard boto3 S3 client and uses a KMS keyring to manage data key encryption. Objects are encrypted before upload and decrypted after download transparently. By default, the client uses AES-GCM with key commitment for content encryption.
- Getting Started: from s3_encryption import S3EncryptionClient, S3EncryptionClientConfig
- Getting Started: from s3_encryption.materials.kms_keyring import KmsKeyring
- Getting Started: kms_client = boto3.client("kms", region_name="us-west-2")
- Getting Started: keyring = KmsKeyring(kms_client, "arn:aws:kms:us-west-2:123456789012:alias/my-key")
- Getting Started: s3_client = boto3.client("s3")
- Getting Started: config = S3EncryptionClientConfig(keyring=keyring)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-s3-encryption-client-python/blob/main/README.md
- README SHA: 708666885a2393be17f41709d02e9ac84c79288f
- Manifests: Makefile, pyproject.toml, requirements.txt, cdk/package.json, test-server/Makefile, test-server/cpp-v2-transition-server/CMakeLists.txt
- Sampled source files: test-server/python-v4-server/src/main.py, test-server/cpp-v2-transition-server/main.cpp, test-server/cpp-v3-server/main.cpp, test-server/go-v3-transition-server/main.go
- Git tree state: captured
- Evidence fingerprint: ccfb1e45c3fb4ed670a3955cf4d44f953bd191ac903827ca641849a6751c28ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
