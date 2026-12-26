# awslabs/aws-marketplace-catalog-api-shapes-for-python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-marketplace-catalog-api-shapes-for-python
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:27:56+00:00

## Project purpose

AWS Marketplace Catalog API Shape Library for Python contains a collection of change type and entity type shapes used in AWS Marketplace Catalog API, modeled using Python classes. You can use this library to serialize to, and deserialize from the JSON payloads needed to programmatically call Catalog API.

## Why this project is used

AWS Marketplace Catalog API Shape Library for Python contains a collection of change type and entity type shapes used in AWS Marketplace Catalog API, modeled using Python classes. You can use this library to serialize to, and deserialize from the JSON payloads needed to programmatically call Catalog API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pydantic
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/__init__.py, src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/models/__init__.py, src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/models/access_endpoint_url.py, src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/models/add_ami_delivery_option_details.py

## Setup and usage

- Usage with AWS SDK for Python (Boto3): This library is intended to be used with AWS SDK for Python. See the link for
- Usage with AWS SDK for Python (Boto3): documentations on how to download and use the SDK.
- Usage with AWS SDK for Python (Boto3): Below is some sample code to make an StartChangeSet call with AddDeliveryOptions change on an Ami product
- Usage with AWS SDK for Python (Boto3): and to deserialize the results of a DescribeEntity call into an object:
- Usage with AWS SDK for Python (Boto3): client = boto3.client("marketplace-catalog", region_name='us-east-1')
- Usage with AWS SDK for Python (Boto3): def ami_add_delivery_options():
- Usage with AWS SDK for Python (Boto3): from aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes.models.add_delivery_options_change_detail import AddDeliveryOptionsChangeDetail
- Usage with AWS SDK for Python (Boto3): from aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes.models.add_version import AddVersion

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-marketplace-catalog-api-shapes-for-python/blob/main/README.md
- README SHA: 82df8f599adac2b3e605c89293d490f1146640d4
- Manifests: requirements.txt, setup.py
- Sampled source files: src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/models/access_endpoint_url.py, src/aws_marketplace_catalog_shapes_amiproduct_1_0_changetypes/models/add_ami_delivery_option_details.py
- Git tree state: captured
- Evidence fingerprint: 757a6ab04986225336d0c88be108536b5561c6c8ef89ba8dca473df18db0cea7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
