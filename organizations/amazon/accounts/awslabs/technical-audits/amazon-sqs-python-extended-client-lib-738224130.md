# awslabs/amazon-sqs-python-extended-client-lib

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sqs-python-extended-client-lib
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:28:29+00:00

## Project purpose

The Amazon SQS Extended Client allows clients to manage Amazon SQS message payloads that exceed the 256 KB message size limit, up to a size of 2 GB. In the event of publishing such large messages, the client accomplishes this feat by storing the actual payload in a S3 bucket and by storing the reference of the stored object in the SQS queue. Similarly, the extended-client is also used for retrieving and dereferencing these references of message objects stored in S3. Thus, the library is used for the following purposes:

## Why this project is used

An extension to the Amazon SQS client that enables sending and receiving messages up to 2GB via Amazon S3.

## Core features

- Specify whether payloads are always stored in Amazon S3 or only when a payload's size exceeds 256 KB.: Specify whether payloads are always stored in Amazon S3 or only when a payload's size exceeds 256 KB.
  - Evidence: README.md#Implements the functionality of amazon-sqs-java-extended-client-lib in Python
- Send a message that references a single message object stored in an Amazon S3 bucket.: Send a message that references a single message object stored in an Amazon S3 bucket.
  - Evidence: README.md#Implements the functionality of amazon-sqs-java-extended-client-lib in Python
- Get the corresponding payload object from an Amazon S3 bucket.: Get the corresponding payload object from an Amazon S3 bucket.
  - Evidence: README.md#Implements the functionality of amazon-sqs-java-extended-client-lib in Python
- Delete the corresponding payload object from an Amazon S3 bucket.: Delete the corresponding payload object from an Amazon S3 bucket.
  - Evidence: README.md#Implements the functionality of amazon-sqs-java-extended-client-lib in Python

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/sqs_extended_client/__init__.py, src/sqs_extended_client/client.py, src/sqs_extended_client/exception_messages.py, src/sqs_extended_client/exceptions.py

## Setup and usage

- Getting Started: * **Sign up for AWS** -- Before you begin, you need an AWS account. For more information about creating an AWS account, see create and activate aws account.
- Getting Started: * **Minimum requirements** -- Python 3.x (or later) and pip
- Getting Started: * **Download** -- Download the latest preview release or pick it up from pip:
- Getting Started: pip install amazon-sqs-extended-client

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sqs-python-extended-client-lib/blob/main/README.md
- README SHA: 3c32c91d075d7215bd3940010f3b8ae52a2f84a7
- Manifests: pyproject.toml
- Sampled source files: src/sqs_extended_client/__init__.py, src/sqs_extended_client/client.py, src/sqs_extended_client/exception_messages.py, src/sqs_extended_client/exceptions.py
- Git tree state: captured
- Evidence fingerprint: a206d8f053c3836078552bdde8e9ad394cb9a7fa1cfa5533bcb559ec56da8bec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
