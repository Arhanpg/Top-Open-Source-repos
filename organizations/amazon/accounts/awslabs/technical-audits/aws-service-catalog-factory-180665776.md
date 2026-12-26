# awslabs/aws-service-catalog-factory

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-service-catalog-factory
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:17:07+00:00

## Project purpose

This is a python3 framework that makes it easier to build multi region AWS Service Catalog portfolios.

## Why this project is used

This is a framework where you define a Service Catalog portfolio, products and versions using YAML. For versions of your products you specify where the source code for them can be found and the framework publishes the portfolio, products and versions in every* AWS Region after validating, linting and testing them.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jinja, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, aws-service-catalog-factory, better-boto, black, boto3, cfn-flip, click, codecov, colorclass, deepmerge, docutils, jinja2, luigi, networkx, nose2, orjson, pylint, recommonmark, requests, setuptools, sphinx, terminaltables, troposphere, yamale
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: servicecatalog_factory/cli.py, servicecatalog_factory/__init__.py, servicecatalog_factory/aws.py, servicecatalog_factory/cloudformation_servicecatalog_deploy_action.py

## Setup and usage

- Getting started: You can read the installation how to
- Getting started: or you can read through the every day use
- Getting started: You can read the documentation to understand the inner

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-service-catalog-factory/blob/master/README.md
- README SHA: 866de437a144ae46a0275092152476097da43928
- Manifests: Makefile, pyproject.toml, setup.py, docs/Makefile, docs/requirements.txt
- Sampled source files: servicecatalog_factory/cli.py, servicecatalog_factory/__init__.py, servicecatalog_factory/aws.py, servicecatalog_factory/cloudformation_servicecatalog_deploy_action.py
- Git tree state: captured
- Evidence fingerprint: d60a58ed2eb1492178533cffed9e9f18d5b64631beac4d0458676710abca618a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
