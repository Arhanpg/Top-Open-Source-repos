# aws-cloudformation/custom-resource-helper

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/custom-resource-helper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:41:07+00:00

## Project purpose

Simplify best practice Custom Resource creation, sending responses to CloudFormation and providing exception, timeout trapping, and detailed configurable logging.

## Why this project is used

Simplify best practice Custom Resource creation, sending responses to CloudFormation and providing exception, timeout trapping, and detailed configurable logging.

## Core features

- Dead simple to use, reduces the complexity of writing a CloudFormation custom resource: Dead simple to use, reduces the complexity of writing a CloudFormation custom resource
  - Evidence: README.md#Features
- Guarantees that CloudFormation will get a response even if an exception is raised: Guarantees that CloudFormation will get a response even if an exception is raised
  - Evidence: README.md#Features
- Returns meaningful errors to CloudFormation Stack events in the case of a failure: Returns meaningful errors to CloudFormation Stack events in the case of a failure
  - Evidence: README.md#Features
- Polling enables run times longer than the lambda 15 minute limit: Polling enables run times longer than the lambda 15 minute limit
  - Evidence: README.md#Features
- JSON logging that includes request id's, stack id's and request type to assist in tracing logs relevant to a: JSON logging that includes request id's, stack id's and request type to assist in tracing logs relevant to a
  - Evidence: README.md#Features
- Catches function timeouts and sends CloudFormation a failure response: Catches function timeouts and sends CloudFormation a failure response
  - Evidence: README.md#Features
- Static typing (mypy) compatible: Static typing (mypy) compatible
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: crhelper/__init__.py, crhelper/log_helper.py, crhelper/resource_helper.py, crhelper/utils.py

## Setup and usage

- Installation: Install into the root folder of your lambda function
- Installation: cd my-lambda-function/
- Installation: pip install crhelper -t .
- Example Usage: This blog covers usage in more detail.
- Example Usage: from __future__ import print_function
- Example Usage: from crhelper import CfnResource
- Example Usage: logger = logging.getLogger(__name__)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/custom-resource-helper/blob/main/README.md
- README SHA: eae5ce92606a263cd3579de1e5a165f4e014f029
- Manifests: requirements.txt, setup.py
- Sampled source files: crhelper/__init__.py, crhelper/log_helper.py, crhelper/resource_helper.py, crhelper/utils.py
- Git tree state: captured
- Evidence fingerprint: b0f3f64c27ac24acf2bc7594602b0cd38c8dff98a2e0e7c154c64ce0b1f7a4d3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
