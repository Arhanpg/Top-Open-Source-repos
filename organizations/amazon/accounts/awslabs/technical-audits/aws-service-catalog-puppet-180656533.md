# awslabs/aws-service-catalog-puppet

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-service-catalog-puppet
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:19:31+00:00

## Project purpose

This is a python3 framework that makes it easier to share multi region AWS Service Catalog portfolios and makes it possible to provision products into accounts declaratively using a metadata based rules engine.

## Why this project is used

This is a framework where you list your AWS accounts with tags and your AWS Service Catalog products with tags or target accounts. The framework works through your lists, dedupes and spots collisions and then provisions the products into your AWS accounts for you. It handles the Portfolio sharing, its acceptance and can provision products cross account and cross region.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jinja, JavaScript, Gherkin, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: MarkupSafe, awacs, aws-service-catalog-puppet, behave, better-boto, black, boto3, cfn-flip, click, codecov, colorama, deepdiff, deepmerge, jinja2, jmespath, js-yaml, luigi, networkx, nose2, orjson, pycodestyle, pylint, pyyaml, recommonmark, requests, serverless-step-functions, setuptools, sphinx, terminaltables, troposphere, yamale
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: servicecatalog_puppet/cli.py, servicecatalog_puppet/__init__.py, servicecatalog_puppet/asset_helpers.py, servicecatalog_puppet/asset_helpers_unit_test.py

## Setup and usage

- Getting started: You can read the installation how to
- Getting started: or you can read through the every day use
- Getting started: You can read the documentation to understand the inner

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-service-catalog-puppet/blob/master/README.md
- README SHA: 49f792f8b718e2335e2c0a482d302587741cc757
- Manifests: Makefile, pyproject.toml, setup.py, docs/Makefile, docs/requirements.txt, tests/continuous-runner/package.json
- Sampled source files: servicecatalog_puppet/cli.py, servicecatalog_puppet/__init__.py, servicecatalog_puppet/asset_helpers.py, servicecatalog_puppet/asset_helpers_unit_test.py
- Git tree state: captured
- Evidence fingerprint: b9daa1d10d8f992f3dc50a1986cc52c6a7b6544cc3d218f4ffbd0f0d0ca8f67c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
