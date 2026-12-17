# awslabs/amazon-sns-python-extended-client-lib

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-sns-python-extended-client-lib
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:17:22+00:00

## Project purpose

pip install amazon-sns-extended-client

## Why this project is used

pip install amazon-sns-extended-client

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/sns_extended_client/__init__.py, src/sns_extended_client/exceptions.py, src/sns_extended_client/session.py, test_integ/__init__.py

## Setup and usage

- Getting Started: * **Sign up for AWS** -- Before you begin, you need an AWS account. For more information about creating an AWS account, see create and activate aws account.
- Getting Started: * **Minimum requirements** -- Python 3.x (or later) and pip
- Getting Started: * **Download** -- Download the latest preview release or pick it up from pip:
- Getting Started: pip install amazon-sns-extended-client

## Limitations and caveats

- Additional attributes available on boto3 SNS client, Topic and PlatformEndpoint objects.: * large_payload_support -- the S3 bucket name that will store large messages.
- Additional attributes available on boto3 SNS client, Topic and PlatformEndpoint objects.: * use_legacy_attribute -- if True, then all published messages use the Legacy reserved message attribute (SQSLargePayloadSize) instead of the current reserved message attribute (ExtendedPayloadSize).
- Additional attributes available on boto3 SNS client, Topic and PlatformEndpoint objects.: * message_size_threshold -- the threshold for storing the message in the large messages bucket. Cannot be less than 0 or greater than 262144. Defaults to 262144.
- Additional attributes available on boto3 SNS client, Topic and PlatformEndpoint objects.: * always_through_s3 -- if True, then all messages will be serialized to S3. Defaults to False
- Additional attributes available on boto3 SNS client, Topic and PlatformEndpoint objects.: * s3_client -- the boto3 S3 client object to use to store objects to S3. Use this if you want to control the S3 client (for example, custom S3 config or credentials). Defaults to boto3.client("s3") on first use if not previously set.
- boto SNS.PlatformEndpoint resource: resource = boto3.resource('sns')
- boto SNS.PlatformEndpoint resource: platform_endpoint = resource.PlatformEndpoint('endpoint-arn')
- boto SNS.PlatformEndpoint resource: platform_endpoint.large_payload_support = 'my-bucket-name'

## Evidence and provenance

- README: https://github.com/awslabs/amazon-sns-python-extended-client-lib/blob/main/README.md
- README SHA: 9a0ff3df22514aeb5b159b3048013ac2ad0331e9
- Manifests: Makefile, pyproject.toml
- Sampled source files: src/sns_extended_client/__init__.py, src/sns_extended_client/exceptions.py, src/sns_extended_client/session.py, test_integ/__init__.py
- Git tree state: captured
- Evidence fingerprint: 60fa3a72bbe2e2eb430a1df3eec4c11df93c545a55b440c87b79e80cae857bbd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
