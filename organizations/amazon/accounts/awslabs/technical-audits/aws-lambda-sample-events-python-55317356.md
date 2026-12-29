# awslabs/aws_lambda_sample_events_python

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws_lambda_sample_events_python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:36:53+00:00

## Project purpose

This small module is meant to help test Python based AWS Lambda functions that get triggered by other AWS services (ex: CodePipeline action). The module will generate an "event" that appears to come from a specified service which can be used to simulate an actual invocation of the function.

## Why this project is used

A Python module for creating sample events to test AWS Lambda functions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pytest, pytest-cov
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_lambda_sample_events/__init__.py, aws_lambda_sample_events/sample_event.py, aws_lambda_sample_events/unknown_service_error.py, setup.py

## Setup and usage

- Installation: pip install aws_lambda_sample_events
- Usage Example: from aws_lambda_sample_events import SampleEvent
- Usage Example: from pprint import pprint
- Usage Example: codepipeline = SampleEvent('codepipeline')
- Usage Example: pprint(codepipeline.event)
- Usage Example: SampleEvent() expects a single string argument representing the name of the AWS Service you would like a sample event for.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws_lambda_sample_events_python/blob/master/README.md
- README SHA: 894a826f5d8d1f22b6860531a08c00ce9403b37a
- Manifests: requirements.txt, setup.py
- Sampled source files: aws_lambda_sample_events/__init__.py, aws_lambda_sample_events/sample_event.py, aws_lambda_sample_events/unknown_service_error.py, setup.py
- Git tree state: captured
- Evidence fingerprint: 2543563bd660e62b804720d57cef1c07517ff96be95ae38263520023090c5d02

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
