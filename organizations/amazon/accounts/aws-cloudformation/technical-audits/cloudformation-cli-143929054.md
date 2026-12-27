# aws-cloudformation/cloudformation-cli

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-cli
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T13:16:52+00:00

## Project purpose

The CloudFormation CLI (cfn) allows you to author your own resource providers, hooks, and modules that can be used by CloudFormation.

## Why this project is used

The CloudFormation Provider Development Toolkit allows you to author your own resource providers and modules that can be used by CloudFormation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: coverage, hypothesis, ipdb, ipython, pre-commit, pylint, pytest, pytest-cov, pytest-localserver, pytest-random-order, twine
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/rpdk/core/cli.py, src/rpdk/core/__init__.py, src/rpdk/core/boto_helpers.py, src/rpdk/core/build_image.py

## Setup and usage

- Installation: This tool can be installed using pip from the Python Package Index (PyPI). It requires Python 3. For resource and hook types, the tool requires at least one language plugin. Language plugins are not needed to create a module type. The language plugins are also available on PyPI and as such can be installed all at once:
- Installation: pip install cloudformation-cli cloudformation-cli-java-plugin cloudformation-cli-go-plugin cloudformation-cli-python-plugin cloudformation-cli-typescript-plugin

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-cli/blob/master/README.md
- README SHA: e8de45bddf67d12a8b35f124255a82ad5a3f9757
- Manifests: requirements.txt, setup.py
- Sampled source files: src/rpdk/core/cli.py, src/rpdk/core/__init__.py, src/rpdk/core/boto_helpers.py, src/rpdk/core/build_image.py
- Git tree state: captured
- Evidence fingerprint: aa8843457f4b81409db84b44ae1d46a0d6edbc34d38e4bf21cc7e5cb5893c057

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
